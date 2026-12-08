# Usage-limiterpluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "UsageLimiter"
include(":app")
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
}
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.usagelimiter"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.usagelimiter"
        minSdk = 29
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
}
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission
        android:name="android.permission.PACKAGE_USAGE_STATS"
        tools:ignore="ProtectedPermissions" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_SPECIAL_USE" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:allowBackup="true"
        android:icon="@android:drawable/ic_lock_idle_alarm"
        android:label="Usage Limiter"
        android:theme="@android:style/Theme.Material.Light.DarkActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".UsageTrackerService"
            android:exported="false"
            android:foregroundServiceType="specialUse">
            <property
                android:name="android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE"
                android:value="Tracks daily screen usage and enforces a 1-hour usage limit" />
        </service>
    </application>
</manifest>
package com.example.usagelimiter

import android.Manifest
import android.app.Activity
import android.app.AppOpsManager
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.os.Process
import android.provider.Settings
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView
import android.widget.Toast

class MainActivity : Activity() {

    private lateinit var statusText: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(48, 64, 48, 48)
        }

        statusText = TextView(this).apply {
            textSize = 18f
            setPadding(0, 0, 0, 32)
        }

        val btnUsagePerm = Button(this).apply {
            text = "1. Grant Usage Access"
            setOnClickListener {
                startActivity(Intent(Settings.ACTION_USAGE_ACCESS_SETTINGS))
            }
        }

        val btnOverlayPerm = Button(this).apply {
            text = "2. Grant Display Over Other Apps"
            setOnClickListener {
                val intent = Intent(
                    Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                    Uri.parse("package:$packageName")
                )
                startActivity(intent)
            }
        }

        val btnStart = Button(this).apply {
            text = "3. Start 1-Hour Tracker"
            setOnClickListener { startTracker() }
        }

        val btnStop = Button(this).apply {
            text = "Stop Tracker"
            setOnClickListener {
                stopService(Intent(this@MainActivity, UsageTrackerService::class.java))
                Toast.makeText(this@MainActivity, "Tracker stopped", Toast.LENGTH_SHORT).show()
            }
        }

        layout.addView(statusText)
        layout.addView(btnUsagePerm)
        layout.addView(btnOverlayPerm)
        layout.addView(btnStart)
        layout.addView(btnStop)
        setContentView(layout)

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            if (checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS)
                != PackageManager.PERMISSION_GRANTED
            ) {
                requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), 100)
            }
        }
    }

    override fun onResume() {
        super.onResume()
        updateStatus()
    }

    private fun startTracker() {
        if (!hasUsageStatsPermission() || !Settings.canDrawOverlays(this)) {
            Toast.makeText(this, "Please grant both permissions first!", Toast.LENGTH_LONG).show()
            return
        }
        startForegroundService(Intent(this, UsageTrackerService::class.java))
        Toast.makeText(this, "Tracker started!", Toast.LENGTH_SHORT).show()
    }

    private fun updateStatus() {
        val usageOk = if (hasUsageStatsPermission()) "Granted" else "Missing"
        val overlayOk = if (Settings.canDrawOverlays(this)) "Granted" else "Missing"
        statusText.text = "Usage Access: $usageOk\nDisplay Over Apps: $overlayOk"
    }

    private fun hasUsageStatsPermission(): Boolean {
        val appOps = getSystemService(Context.APP_OPS_SERVICE) as AppOpsManager
        val mode = appOps.unsafeCheckOpNoThrow(
            AppOpsManager.OPSTR_GET_USAGE_STATS,
            Process.myUid(),
            packageName
        )
        return mode == AppOpsManager.MODE_ALLOWED
    }
}
package com.example.usagelimiter

import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.app.usage.UsageEvents
import android.app.usage.UsageStatsManager
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.content.pm.ServiceInfo
import android.os.Build
import android.os.Handler
import android.os.IBinder
import android.os.Looper
import android.os.PowerManager
import android.widget.Toast
import java.util.Calendar

class UsageTrackerService : Service() {

    companion object {
        private const val CHANNEL_ID = "usage_tracker_channel"
        private const val NOTIFICATION_ID = 101

        // 1 Hour = 60 * 60 * 1000L (Change to 15_000L to test in 15 seconds!)
        private const val LIMIT_MS = 60 * 60 * 1000L
        private const val CHECK_INTERVAL_MS = 3000L
    }

    private val handler = Handler(Looper.getMainLooper())
    private lateinit var usageStatsManager: UsageStatsManager
    private lateinit var powerManager: PowerManager
    private lateinit var notificationManager: NotificationManager
    private val ignoredPackages = mutableSetOf<String>()

    private val checkRunnable = object : Runnable {
        override fun run() {
            checkUsageAndEnforce()
            handler.postDelayed(this, CHECK_INTERVAL_MS)
        }
    }

    override fun onCreate() {
        super.onCreate()
        usageStatsManager = getSystemService(Context.USAGE_STATS_SERVICE) as UsageStatsManager
        powerManager = getSystemService(Context.POWER_SERVICE) as PowerManager
        notificationManager = getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

        ignoredPackages.add(packageName)
        ignoredPackages.add("com.android.systemui")
        ignoredPackages.add("com.android.settings")
        getLauncherPackageName()?.let { ignoredPackages.add(it) }

        createNotificationChannel()
        val notification = buildNotification("Tracking phone usage...")

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
            startForeground(
                NOTIFICATION_ID,
                notification,
                ServiceInfo.FOREGROUND_SERVICE_TYPE_SPECIAL_USE
            )
        } else {
            startForeground(NOTIFICATION_ID, notification)
        }

        handler.post(checkRunnable)
    }

    private fun checkUsageAndEnforce() {
        val (totalUsageMs, currentApp) = getTodayUsageAndForegroundApp()
        val minutesUsed = totalUsageMs / 60_000

        notificationManager.notify(
            NOTIFICATION_ID,
            buildNotification("Used today: $minutesUsed / 60 mins")
        )

        if (totalUsageMs >= LIMIT_MS && currentApp != null && !ignoredPackages.contains(currentApp)) {
            Toast.makeText(this, "1-hour usage limit reached!", Toast.LENGTH_SHORT).show()

            val homeIntent = Intent(Intent.ACTION_MAIN).apply {
                addCategory(Intent.CATEGORY_HOME)
                flags = Intent.FLAG_ACTIVITY_NEW_TASK
            }
            startActivity(homeIntent)
        }
    }

    private fun getTodayUsageAndForegroundApp(): Pair<Long, String?> {
        val cal = Calendar.getInstance().apply {
            set(Calendar.HOUR_OF_DAY, 0)
            set(Calendar.MINUTE, 0)
            set(Calendar.SECOND, 0)
            set(Calendar.MILLISECOND, 0)
        }
        val startOfDay = cal.timeInMillis
        val now = System.currentTimeMillis()

        val events = usageStatsManager.queryEvents(startOfDay, now)
        val event = UsageEvents.Event()

        var activePkg: String? = null
        var activeStart = 0L
        var totalUsageMs = 0L

        while (events.hasNextEvent()) {
            events.getNextEvent(event)
            val pkg = event.packageName

            when (event.eventType) {
                UsageEvents.Event.ACTIVITY_RESUMED -> {
                    if (activePkg != null && activePkg != pkg && !ignoredPackages.contains(activePkg)) {
                        totalUsageMs += (event.timeStamp - activeStart).coerceAtLeast(0L)
                    }
                    activePkg = pkg
                    activeStart = event.timeStamp
                }
                UsageEvents.Event.ACTIVITY_PAUSED -> {
                    if (activePkg == pkg) {
                        if (!ignoredPackages.contains(pkg)) {
                            totalUsageMs += (event.timeStamp - activeStart).coerceAtLeast(0L)
                        }
                        activePkg = null
                    }
                }
                UsageEvents.Event.SCREEN_NON_INTERACTIVE -> {
                    if (activePkg != null && !ignoredPackages.contains(activePkg)) {
                        totalUsageMs += (event.timeStamp - activeStart).coerceAtLeast(0L)
                    }
                    activePkg = null
                }
            }
        }

        if (activePkg != null && !ignoredPackages.contains(activePkg) && powerManager.isInteractive) {
            totalUsageMs += (now - activeStart).coerceAtLeast(0L)
        }

        return Pair(totalUsageMs, activePkg)
    }

    private fun getLauncherPackageName(): String? {
        val intent = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_HOME)
        val resolveInfo = packageManager.resolveActivity(intent, PackageManager.MATCH_DEFAULT_ONLY)
        return resolveInfo?.activityInfo?.packageName
    }

    private fun createNotificationChannel() {
        val channel = NotificationChannel(
            CHANNEL_ID,
            "Usage Tracker",
            NotificationManager.IMPORTANCE_LOW
        )
        notificationManager.createNotificationChannel(channel)
    }

    private fun buildNotification(text: String): Notification {
        return Notification.Builder(this, CHANNEL_ID)
            .setContentTitle("Phone Usage Limiter Active")
            .setContentText(text)
            .setSmallIcon(android.R.drawable.ic_lock_idle_alarm)
            .setOngoing(true)
            .build()
    }

    override fun onDestroy() {
        handler.removeCallbacks(checkRunnable)
        super.onDestroy()
    }

    override fun onBind(intent: Intent?): IBinder? = null
}
name: Build APK

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6
        with:
          gradle-version: '8.11.1'
          cache-provider: basic

      - name: Build Debug APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: UsageLimiter-APK
          path: app/build/outputs/apk/debug/app-debug.apk
