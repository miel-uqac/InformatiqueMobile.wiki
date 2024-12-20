### Mots clés
`Vibrator`, `HapticFeedback`

### Exemple
_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.VIBRATE" />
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
Cet exemple montre comment utiliser l'API `Vibrator` sur Android pour déclencher des vibrations. La fonction `vibrateDevice` gère à la fois les vibrations simples (en utilisant une durée spécifiée) et les vibrations personnalisées avec un modèle (en utilisant un tableau d'intervalles de temps). L'instance de `Vibrator` est initialisée dans la fonction et les vibrations sont déclenchées en fonction des paramètres fournis. De plus, `hapticFeedback.performHapticFeedback` est utilisé pour déclencher des rétroactions haptiques brèves et prédéfinies lors des interactions avec l'interface, comme les appuis sur les boutons.

### Documentation
* https://developer.android.com/reference/android/os/Vibrator
