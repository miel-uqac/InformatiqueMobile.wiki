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
    var mediaRecorder: MediaRecorder? by remember { mutableStateOf(null) }

    DisposableEffect(isMonitoring) {
        if (isMonitoring) {
            val outputFile = File.createTempFile("temp_record", ".3gp").absolutePath

            mediaRecorder = MediaRecorder().apply {
                setAudioSource(MediaRecorder.AudioSource.MIC)
                setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP)
                setOutputFile(outputFile)
                setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB)
                prepare()
                start()
            }

            val job = CoroutineScope(Dispatchers.IO).launch {
                while (isMonitoring) {
                    amplitude = mediaRecorder?.maxAmplitude ?: 0
                    delay(100) // Update every 100 ms
                }
            }

            onDispose {
                job.cancel()
                mediaRecorder?.stop()
                mediaRecorder?.release()
                mediaRecorder = null
            }
        }

        onDispose { }
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        Text(text = "Amplitude: $amplitude", style = MaterialTheme.typography.headlineMedium)
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = { isMonitoring = !isMonitoring }) {
            Text(if (isMonitoring) "Stop Monitoring" else "Start Monitoring")
        }
    }
}
```

### Explication
TODO

### Documentation
* https://developer.android.com/media/platform/mediarecorder