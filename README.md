name: Build APK
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Write project
        run: |
          mkdir -p app/src/main/java/com/raidalarm
          cat > settings.gradle.kts <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = "RaidAlarm"
          include(":app")
          EOF
          cat > build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application") version "8.5.2" apply false
              id("org.jetbrains.kotlin.android") version "1.9.24" apply false
          }
          EOF
          cat > app/build.gradle.kts <<'EOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }
          android {
              namespace = "com.raidalarm"
              compileSdk = 34
              defaultConfig {
                  applicationId = "com.raidalarm"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 1
                  versionName = "1.0"
              }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = "17" }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
              <application
                  android:label="Raid Alarm"
                  android:allowBackup="false"
                  android:theme="@android:style/Theme.DeviceDefault.Light">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
                  <service
                      android:name=".RaidListenerService"
                      android:exported="true"
                      android:label="Raid Alarm"
                      android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE">
                      <intent-filter>
                          <action android:name="android.service.notification.NotificationListenerService" />
                      </intent-filter>
                  </service>
                  <receiver android:name=".StopReceiver" android:exported="false" />
              </application>
          </manifest>
          EOF
          cat > app/src/main/java/com/raidalarm/RaidListenerService.kt <<'EOF'
          package com.raidalarm

          import android.app.*
          import android.content.*
          import android.graphics.drawable.Icon
          import android.media.*
          import android.os.*
          import android.service.notification.*
          import java.util.Locale

          const val DEFAULT_PHRASE = "наносит урон вашей базе"
          private const val CH = "raid"

          class RaidListenerService : NotificationListenerService() {
              override fun onNotificationPosted(sbn: StatusBarNotification) {
                  if (sbn.packageName == packageName) return
                  val e = sbn.notification.extras
                  val text = listOf(Notification.EXTRA_TITLE, Notification.EXTRA_TEXT, Notification.EXTRA_BIG_TEXT)
                      .joinToString(" ") { e.getCharSequence(it)?.toString() ?: "" }.trim()
                  val p = getSharedPreferences("p", MODE_PRIVATE)
                  if (text.isNotEmpty()) p.edit().putString("last", sbn.packageName + ": " + text).apply()
                  val phrase = (p.getString("phrase", DEFAULT_PHRASE) ?: "").trim().lowercase(Locale.ROOT)
                  if (phrase.isNotEmpty() && text.lowercase(Locale.ROOT).contains(phrase)) {
                      AlarmPlayer.start(applicationContext)
                  }
              }
          }

          object AlarmPlayer {
              private var player: MediaPlayer? = null
              private val handler = Handler(Looper.getMainLooper())

              fun start(ctx: Context) {
                  stop(ctx)
                  try {
                      val am = ctx.getSystemService(AudioManager::class.java)
                      am.setStreamVolume(AudioManager.STREAM_ALARM, am.getStreamMaxVolume(AudioManager.STREAM_ALARM), 0)
                  } catch (e: Exception) {}
                  try {
                      val uri = RingtoneManager.getDefaultUri(RingtoneManager.TYPE_ALARM)
                          ?: RingtoneManager.getDefaultUri(RingtoneManager.TYPE_RINGTONE)
                      player = MediaPlayer().apply {
                          setAudioAttributes(
                              AudioAttributes.Builder()
                                  .setUsage(AudioAttributes.USAGE_ALARM)
                                  .setContentType(AudioAttributes.CONTENT_TYPE_SONIFICATION)
                                  .build()
                          )
                          setDataSource(ctx, uri)
                          isLooping = true
                          prepare()
                          start()
                      }
                  } catch (e: Exception) {}
                  notifyStop(ctx)
                  handler.postDelayed({ stop(ctx) }, 60_000)
              }

              fun stop(ctx: Context) {
                  handler.removeCallbacksAndMessages(null)
                  try { player?.stop() } catch (e: Exception) {}
                  player?.release()
                  player = null
                  ctx.getSystemService(NotificationManager::class.java).cancel(1)
              }

              private fun notifyStop(ctx: Context) {
                  val nm = ctx.getSystemService(NotificationManager::class.java)
                  val ch = NotificationChannel(CH, "Рейд", NotificationManager.IMPORTANCE_HIGH)
                  ch.setSound(null, null)
                  nm.createNotificationChannel(ch)
                  val flags = PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
                  val stop = PendingIntent.getBroadcast(ctx, 0, Intent(ctx, StopReceiver::class.java), flags)
                  val open = PendingIntent.getActivity(ctx, 1, Intent(ctx, MainActivity::class.java), flags)
                  val action = Notification.Action.Builder(
                      Icon.createWithResource(ctx, android.R.drawable.ic_menu_close_clear_cancel), "СТОП", stop
                  ).build()
                  val n = Notification.Builder(ctx, CH)
                      .setSmallIcon(android.R.drawable.ic_lock_idle_alarm)
                      .setContentTitle("Рейд на базу!")
                      .setContentText("Нажми СТОП, чтобы выключить")
                      .setContentIntent(open)
                      .addAction(action)
                      .setOngoing(true)
                      .build()
                  nm.notify(1, n)
              }
          }

          class StopReceiver : BroadcastReceiver() {
              override fun onReceive(c: Context, i: Intent) {
                  AlarmPlayer.stop(c)
              }
          }
          EOF
          cat > app/src/main/java/com/raidalarm/MainActivity.kt <<'EOF'
          package com.raidalarm

          import android.Manifest
          import android.app.Activity
          import android.content.Intent
          import android.os.Build
          import android.os.Bundle
          import android.provider.Settings
          import android.widget.*

          class MainActivity : Activity() {
              private lateinit var status: TextView
              private lateinit var last: TextView

              override fun onCreate(b: Bundle?) {
                  super.onCreate(b)
                  if (Build.VERSION.SDK_INT >= 33) {
                      requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), 1)
                  }
                  val prefs = getSharedPreferences("p", MODE_PRIVATE)
                  val pad = (16 * resources.displayMetrics.density).toInt()
                  val root = LinearLayout(this)
                  root.orientation = LinearLayout.VERTICAL
                  root.setPadding(pad, pad, pad, pad)

                  fun btn(t: String, a: () -> Unit) {
                      val bt = Button(this)
                      bt.text = t
                      bt.setOnClickListener { a() }
                      root.addView(bt)
                  }

                  status = TextView(this)
                  status.textSize = 18f
                  root.addView(status)

                  btn("1. Включить доступ к уведомлениям") {
                      startActivity(Intent(Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS))
                  }
                  btn("2. Батарея: без ограничений") {
                      startActivity(Intent(Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS))
                  }

                  val phrase = EditText(this)
                  phrase.setText(prefs.getString("phrase", DEFAULT_PHRASE))
                  root.addView(TextView(this).apply { text = "\nФраза в уведомлении, на которую звенеть:" })
                  root.addView(phrase)
                  btn("Сохранить фразу") {
                      prefs.edit().putString("phrase", phrase.text.toString().trim()).apply()
                      Toast.makeText(this, "Сохранено", Toast.LENGTH_SHORT).show()
                  }
                  btn("Тест будильника") { AlarmPlayer.start(this) }
                  btn("СТОП") { AlarmPlayer.stop(this) }

                  last = TextView(this)
                  root.addView(last)
                  setContentView(ScrollView(this).apply { addView(root) })
              }

              override fun onResume() {
                  super.onResume()
                  val on = Settings.Secure.getString(contentResolver, "enabled_notification_listeners")
                      ?.contains(packageName) == true
                  status.text = if (on) "Доступ к уведомлениям: ВКЛЮЧЁН" else "Доступ к уведомлениям: ВЫКЛЮЧЕН"
                  last.text = "\nПоследнее уведомление в телефоне:\n" +
                      getSharedPreferences("p", MODE_PRIVATE).getString("last", "пока нет")
              }
          }
          EOF
      - name: Build
        run: gradle assembleDebug --no-daemon
      - name: Release
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh release create "v${{ github.run_number }}" app/build/outputs/apk/debug/app-debug.apk --title "Raid Alarm v${{ github.run_number }}" --notes "APK"
        
