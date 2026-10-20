### Mots clés
TODO

### Exemple
_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.USE_EXACT_ALARM" />

<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />

<application
  ...

  <receiver android:name=".AlarmReceiver" android:exported="false" />
  <receiver android:name=".BootReceiver" android:exported="true">
    <intent-filter>
      <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
  </receiver>
```

_AlarmReceiver.kt_
```kotlin
class AlarmReceiver : BroadcastReceiver() {

    override fun onReceive(context: Context, intent: Intent) {
        val notificationManager = context.getSystemService(NotificationManager::class.java)

        val channel = NotificationChannel(CHANNEL_ID, "Alarm", NotificationManager.IMPORTANCE_HIGH).apply {
            setSound(
                RingtoneManager.getDefaultUri(RingtoneManager.TYPE_ALARM),
                AudioAttributes.Builder().setUsage(AudioAttributes.USAGE_ALARM).build()
            )
            enableVibration(true)
        }
        notificationManager.createNotificationChannel(channel)

        val openApp = PendingIntent.getActivity(
            context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE
        )

        val notification = NotificationCompat.Builder(context, CHANNEL_ID)
            .setSmallIcon(android.R.drawable.ic_lock_idle_alarm)
            .setContentTitle("Alarme")
            .setContentText("C'est l'heure !")
            .setCategory(NotificationCompat.CATEGORY_ALARM)
            .setContentIntent(openApp)
            .setAutoCancel(true)
            .build()

        notification.flags = notification.flags or Notification.FLAG_INSISTENT

        notificationManager.notify(1, notification)
    }

    companion object {
        const val CHANNEL_ID = "alarm_channel"
    }
}
```

_BootReceiver.kt_
```kotlin
class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action != Intent.ACTION_BOOT_COMPLETED) return

        val prefs = context.getSharedPreferences("alarm", Context.MODE_PRIVATE)
        val alarmAt = prefs.getLong("alarmAt", 0L)

        if (alarmAt > System.currentTimeMillis()) {
            setAlarm(context, alarmAt)
        }
    }
}
```

_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MyApplicationSimpleAlarmTheme {
                Surface(Modifier.fillMaxSize()) { AlarmScreen() }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun AlarmScreen() {
    val context = LocalContext.current
    val timeState = rememberTimePickerState()
    val prefs = remember { context.getSharedPreferences("alarm", Context.MODE_PRIVATE) }

    var alarmAt by remember { mutableLongStateOf(prefs.getLong("alarmAt", 0L)) }

    val status = if (alarmAt > System.currentTimeMillis())
        "Alarme programmée pour " + SimpleDateFormat("HH:mm, d MMM yyyy", Locale.getDefault()).format(Date(alarmAt))
        else "Aucune alarme programmée"

    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { }

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        TimePicker(state = timeState)
        Spacer(Modifier.height(24.dp))

        Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
            Button(onClick = {
                if (Build.VERSION.SDK_INT >= 33) {
                    permissionLauncher.launch(Manifest.permission.POST_NOTIFICATIONS)
                }
                val triggerAt = nextOccurrence(timeState.hour, timeState.minute)
                val ok = setAlarm(context, triggerAt)
                if (ok) {
                    prefs.edit { putLong("alarmAt", triggerAt) }
                    alarmAt = triggerAt
                }
            }) { Text("Programmer l'alarme") }

            OutlinedButton(onClick = {
                cancelAlarm(context)
                prefs.edit { remove("alarmAt") }
                alarmAt = 0L
            }) { Text("Annuler") }
        }

        Spacer(Modifier.height(16.dp))
        Text(status)
    }
}

private fun nextOccurrence(hour: Int, minute: Int): Long {
    val cal = Calendar.getInstance().apply {
        set(Calendar.HOUR_OF_DAY, hour)
        set(Calendar.MINUTE, minute)
        set(Calendar.SECOND, 0)
        set(Calendar.MILLISECOND, 0)
        if (timeInMillis <= System.currentTimeMillis()) add(Calendar.DAY_OF_YEAR, 1)
    }
    return cal.timeInMillis
}

private fun alarmPendingIntent(context: Context): PendingIntent =
    PendingIntent.getBroadcast(
        context, 0, Intent(context, AlarmReceiver::class.java),
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
    )

fun setAlarm(context: Context, triggerAtMillis: Long): Boolean {
    val alarmManager = context.getSystemService(AlarmManager::class.java)
    val showIntent = PendingIntent.getActivity(
        context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE
    )

    return try {
        alarmManager.setAlarmClock(
            AlarmManager.AlarmClockInfo(triggerAtMillis, showIntent),
            alarmPendingIntent(context)
        )
        true
    } catch (e: SecurityException) {
        false
    }
}

private fun cancelAlarm(context: Context) {
    context.getSystemService(AlarmManager::class.java).cancel(alarmPendingIntent(context))
}
```

### Explication
TODO

### Documentation
* TODO