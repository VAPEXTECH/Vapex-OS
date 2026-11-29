Vapex OS Launcher 0.2 — полный исходный код


================ FILE: VapexOS_Launcher_0_2/.github/workflows/build.yml ================

name: Build Vapex OS APK
on:
  workflow_dispatch:
  push:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v3
      - uses: android-actions/setup-android@v3
      - name: Build debug APK
        run: |
          gradle --version
          gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: VapexOS-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk


================ FILE: VapexOS_Launcher_0_2/README.md ================

# Vapex OS Launcher 0.2

Starter Android TV launcher source. Not a firmware and not tested on the Yandex TV hardware.

## Build from a phone using GitHub Actions
1. Create a GitHub repository and upload the contents of this folder (including `.github/workflows/build.yml`).
2. Open the repository's Actions tab.
3. Run **Build Vapex OS APK** (or push to `main`).
4. Open the completed workflow run and download the `VapexOS-debug-apk` artifact.
5. Extract the APK and install it on a test Android device first.

## Notes
- Android TV D-pad focus and click-to-launch are implemented.
- The app queries apps exposing Leanback or standard launcher activities.
- Quick launch shortcuts only work if the corresponding package is installed and matches the package names listed in MainActivity.
- This is a regular user app. It does not replace YaOS X, remove system ads, add TV channels, guarantee YouTube availability, or integrate Alice.
- Android/YaOS may restrict changing the default HOME app. Keep the original launcher available.


================ FILE: VapexOS_Launcher_0_2/app/build.gradle ================

plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}
android {
    namespace 'com.vapex.os'
    compileSdk 34
    defaultConfig {
        applicationId 'com.vapex.os'
        minSdk 26
        targetSdk 32
        versionCode 2
        versionName '0.2'
    }
}


================ FILE: VapexOS_Launcher_0_2/app/src/main/AndroidManifest.xml ================

<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-feature android:name="android.software.leanback" android:required="false" />
    <uses-feature android:name="android.hardware.touchscreen" android:required="false" />
    <queries>
        <intent><action android:name="android.intent.action.MAIN" /><category android:name="android.intent.category.LEANBACK_LAUNCHER" /></intent>
        <intent><action android:name="android.intent.action.MAIN" /><category android:name="android.intent.category.LAUNCHER" /></intent>
    </queries>
    <application android:theme="@style/AppTheme" android:label="Vapex OS"
        android:allowBackup="false" android:supportsRtl="true">
        <activity android:name=".MainActivity" android:exported="true" android:screenOrientation="landscape">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.HOME" />
                <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>
    </application>
</manifest>


================ FILE: VapexOS_Launcher_0_2/app/src/main/java/com/vapex/os/MainActivity.kt ================

package com.vapex.os

import android.app.Activity
import android.content.Intent
import android.content.pm.ResolveInfo
import android.graphics.Color
import android.graphics.Typeface
import android.graphics.drawable.GradientDrawable
import android.os.Bundle
import android.view.Gravity
import android.view.View
import android.view.ViewGroup
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import android.widget.Toast

class MainActivity : Activity() {
    private val purple = Color.rgb(166, 107, 255)
    private lateinit var appList: LinearLayout

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.decorView.systemUiVisibility = (View.SYSTEM_UI_FLAG_FULLSCREEN
            or View.SYSTEM_UI_FLAG_HIDE_NAVIGATION or View.SYSTEM_UI_FLAG_IMMERSIVE_STICKY)
        render()
    }

    private fun render() {
        val page = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(32, 18, 32, 22)
            background = GradientDrawable(GradientDrawable.Orientation.TL_BR,
                intArrayOf(Color.rgb(5,5,12), Color.rgb(24,12,42), Color.BLACK))
        }
        setContentView(page)

        val header = LinearLayout(this).apply { gravity = Gravity.CENTER_VERTICAL }
        header.addView(text("♛  Vapex OS", 28f, Color.WHITE, true),
            LinearLayout.LayoutParams(0, -2, 1f))
        header.addView(text("ANDROID TV  •  0.2", 13f, 0xFFBEB2D2.toInt(), true))
        page.addView(header)

        val hero = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER_VERTICAL
            setPadding(26, 18, 26, 18)
            background = glass(28, Color.argb(48, 150, 90, 255), Color.argb(105,255,255,255))
        }
        hero.addView(text("Твой телевизор. Твои правила.", 29f, Color.WHITE, true))
        hero.addView(text("Премиальный интерфейс Vapex OS", 16f, 0xFFD4C9E8.toInt(), false))
        page.addView(hero, LinearLayout.LayoutParams(-1, 125).apply { topMargin = 20 })

        page.addView(text("БЫСТРЫЙ ЗАПУСК", 14f, 0xFFC9A9FF.toInt(), true).apply {
            setPadding(2, 22, 0, 10)
        })
        val quick = LinearLayout(this).apply { orientation = LinearLayout.HORIZONTAL }
        val shortcuts = listOf("YouTube" to "▶", "Кинопоиск" to "К", "Музыка" to "♫", "Все приложения" to "▦")
        shortcuts.forEach { (name, symbol) ->
            quick.addView(card(symbol, name) { launchByName(name) },
                LinearLayout.LayoutParams(0, 94, 1f).apply { marginEnd = 10 })
        }
        page.addView(quick)

        page.addView(text("УСТАНОВЛЕННЫЕ ПРИЛОЖЕНИЯ", 14f, 0xFFC9A9FF.toInt(), true).apply {
            setPadding(2, 22, 0, 10)
        })
        val scroll = ScrollView(this)
        appList = LinearLayout(this).apply { orientation = LinearLayout.VERTICAL }
        scroll.addView(appList)
        page.addView(scroll, LinearLayout.LayoutParams(-1, 0, 1f))
        refreshApps()

        page.addView(text("Стрелки — перемещение   •   OK — запуск   •   Vapex OS 0.2",
            12f, 0xFF81788F.toInt(), false).apply { setPadding(2, 10, 0, 0) })
    }

    private fun refreshApps() {
        appList.removeAllViews()
        val intents = listOf(
            Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LEANBACK_LAUNCHER),
            Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
        )
        val found = LinkedHashMap<String, ResolveInfo>()
        intents.forEach { intent ->
            packageManager.queryIntentActivities(intent, 0).forEach { info ->
                val pkg = info.activityInfo?.packageName ?: return@forEach
                if (pkg != packageName) found[pkg] = info
            }
        }
        if (found.isEmpty()) {
            appList.addView(text("Не удалось получить список приложений на этом устройстве.",
                15f, Color.LTGRAY, false))
            return
        }
        found.values.sortedBy { it.loadLabel(packageManager).toString().lowercase() }.forEach { info ->
            val title = info.loadLabel(packageManager).toString()
            val pkg = info.activityInfo.packageName
            val row = LinearLayout(this).apply {
                orientation = LinearLayout.HORIZONTAL
                gravity = Gravity.CENTER_VERTICAL
                setPadding(14, 8, 14, 8)
                background = glass(16, Color.argb(30,255,255,255), Color.argb(65,255,255,255))
                isFocusable = true
                isFocusableInTouchMode = true
                setOnFocusChangeListener { v, focused ->
                    v.background = if (focused) glass(16, Color.argb(95,130,65,240),
                        Color.argb(220,205,170,255)) else glass(16,
                        Color.argb(30,255,255,255), Color.argb(65,255,255,255))
                }
                setOnClickListener { launchPackage(pkg) }
            }
            val icon = info.loadIcon(packageManager)
            val iconView = android.widget.ImageView(this).apply {
                setImageDrawable(icon)
                layoutParams = LinearLayout.LayoutParams(42,42).apply { marginEnd = 14 }
            }
            row.addView(iconView)
            row.addView(text(title, 17f, Color.WHITE, true), LinearLayout.LayoutParams(0,-2,1f))
            row.addView(text("ОТКРЫТЬ  ›", 11f, 0xFFD2B9FF.toInt(), true))
            appList.addView(row, LinearLayout.LayoutParams(-1, 64).apply { bottomMargin = 8 })
        }
        appList.getChildAt(0)?.requestFocus()
    }

    private fun launchByName(name: String) {
        val target = when(name) {
            "YouTube" -> listOf("com.google.android.youtube.tv", "com.google.android.youtube")
            "Кинопоиск" -> listOf("ru.kinopoisk")
            "Музыка" -> listOf("ru.yandex.music")
            else -> emptyList()
        }
        for (pkg in target) if (launchPackage(pkg, false)) return
        if (name == "Все приложения") refreshApps()
        else Toast.makeText(this, "Не найдено установленное приложение $name. Ищи его ниже в списке.",
            Toast.LENGTH_LONG).show()
    }

    private fun launchPackage(pkg: String, showError: Boolean = true): Boolean {
        val intent = packageManager.getLeanbackLaunchIntentForPackage(pkg)
            ?: packageManager.getLaunchIntentForPackage(pkg)
        if (intent != null) {
            return try { startActivity(intent); true } catch (_: Exception) { false }
        }
        if (showError) Toast.makeText(this, "Не удалось открыть приложение", Toast.LENGTH_SHORT).show()
        return false
    }

    private fun card(symbol: String, title: String, action: () -> Unit): View =
        LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            isFocusable = true
            isFocusableInTouchMode = true
            background = glass(20, Color.argb(40,255,255,255), Color.argb(85,255,255,255))
            addView(text(symbol, 27f, Color.WHITE, true))
            addView(text(title, 13f, Color.WHITE, true))
            setOnFocusChangeListener { v, f ->
                v.background = if (f) glass(20, Color.argb(100,130,65,240),
                    Color.argb(220,205,170,255)) else glass(20,
                    Color.argb(40,255,255,255), Color.argb(85,255,255,255))
            }
            setOnClickListener { action() }
        }

    private fun text(s: String, size: Float, color: Int, bold: Boolean) = TextView(this).apply {
        text = s; textSize = size; setTextColor(color)
        typeface = Typeface.create("sans-serif", if (bold) Typeface.BOLD else Typeface.NORMAL)
        gravity = Gravity.CENTER_VERTICAL
    }

    private fun glass(radius: Int, fill: Int, stroke: Int) = GradientDrawable().apply {
        cornerRadius = radius.toFloat(); setColor(fill); setStroke(2, stroke)
    }
}


================ FILE: VapexOS_Launcher_0_2/app/src/main/res/values/styles.xml ================

<resources>
<style name="AppTheme" parent="@android:style/Theme.Material.NoActionBar">
    <item name="android:fontFamily">sans</item>
    <item name="android:windowLightStatusBar">false</item>
    <item name="android:windowFullscreen">true</item>
    <item name="android:colorAccent">#A66BFF</item>
    <item name="android:windowBackground">#08070D</item>
</style>
</resources>


================ FILE: VapexOS_Launcher_0_2/build.gradle ================

plugins {
    id 'com.android.application' version '8.2.2' apply false
    id 'org.jetbrains.kotlin.android' version '1.9.22' apply false
}


================ FILE: VapexOS_Launcher_0_2/gradle.properties ================

org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official


================ FILE: VapexOS_Launcher_0_2/settings.gradle ================

pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement { repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS); repositories { google(); mavenCentral() } }
rootProject.name = "VapexOS"
include(":app")
