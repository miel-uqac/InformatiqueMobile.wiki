### Mots clés
`MediaRecorder`, `permission`

### Exemple
_AndroidManifest.xml_
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <application>
        ...
    </application>

</manifest>
```
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        ActivityCompat.requestPermissions(this, arrayOf(Manifest.permission.RECORD_AUDIO), 0)

        setContent {
            MyMicApplicationTheme {
                MicrophoneAmplitudeApp()
            }
        }
    }
}

@Composable
fun MicrophoneAmplitudeApp() {
    var amplitude by remember { mutableIntStateOf(0) }
    var isMonitoring by remember { mutableStateOf(false) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        Text(text = "Amplitude: $amplitude", style = MaterialTheme.typography.headlineMedium)
        Spacer(modifier = Modifier.height(16.dp))

        Button(
            onClick = {
                if (isMonitoring) {
                    isMonitoring = false
                } else {
                    isMonitoring = true
                    val outputFile = File.createTempFile("temp_record", ".3gp").absolutePath

                    val mediaRecorder = MediaRecorder().apply {
                        setAudioSource(MediaRecorder.AudioSource.MIC)
                        setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP)
                        setOutputFile(outputFile)
                        setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB)
                        prepare()
                        start()
                    }

                    CoroutineScope(Dispatchers.IO).launch {
                        try {
                            while (isMonitoring) {
                                amplitude = mediaRecorder.maxAmplitude
                                delay(100) // Update every 100 ms
                            }
                        } finally {
                            mediaRecorder.stop()
                            mediaRecorder.release()
                        }
                    }
                }
            }
        ) {
            Text(if (isMonitoring) "Stop Monitoring" else "Start Monitoring")
        }
    }
}
```

### Explication
Le microphone est activé via `MediaRecorder`, qui enregistre le son dans un fichier temporaire (`outputFile`). Une coroutine est ensuite lancée pour surveiller en arrière-plan l’amplitude sonore (`mediaRecorder.maxAmplitude`), mise à jour à des intervalles réguliers de 100 ms.

### Documentation
* https://developer.android.com/media/platform/mediarecorder
* https://developer.android.com/kotlin/coroutines