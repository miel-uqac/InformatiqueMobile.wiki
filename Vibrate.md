### Mots clés
TODO

### Exemple
_AndroidManifest.xml_
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.VIBRATE" />

    <application>
        ...
    </application>

</manifest>
```

_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {

    private lateinit var vibrator: Vibrator

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        vibrator = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            val vibratorManager = getSystemService(VibratorManager::class.java)
            vibratorManager?.defaultVibrator!!
        } else {
            getSystemService(Vibrator::class.java)!!
        }

        setContent {
            MyVibrateApplicationTheme {
                VibrationScreen(vibrator)
            }
        }
    }
}

@Composable
fun VibrationScreen(vibrator: Vibrator) {
    val hapticFeedback = LocalHapticFeedback.current

    Box(
        modifier = Modifier.fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        Column(horizontalAlignment = Alignment.CenterHorizontally) {
            Text("Select a vibration type:")
            Spacer(modifier = Modifier.height(16.dp))

            Button(onClick = {
                hapticFeedback.performHapticFeedback(androidx.compose.ui.hapticfeedback.HapticFeedbackType.LongPress)
            }) { Text("Short Vibration (around 100ms)") }

            Button(onClick = {
                vibrateDevice(vibrator, 1000)
            }) { Text("Long Vibration (1000ms)") }

            Button(onClick = {
                val pattern = longArrayOf(0, 200, 100, 300)
                vibratePattern(vibrator, pattern)
            }) { Text("Patterned Vibration") }
        }
    }
}

fun vibrateDevice(vibrator: Vibrator, duration: Long) {
    vibrator.cancel()
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        vibrator.vibrate(VibrationEffect.createOneShot(duration, VibrationEffect.DEFAULT_AMPLITUDE))
    } else {
        vibrator.vibrate(duration)
    }
}

fun vibratePattern(vibrator: Vibrator, pattern: LongArray) {
    vibrator.cancel()
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        vibrator.vibrate(VibrationEffect.createWaveform(pattern, -1))
    } else {
        vibrator.vibrate(pattern, -1)
    }
}
```

### Explication
TODO

### Documentation
TODO