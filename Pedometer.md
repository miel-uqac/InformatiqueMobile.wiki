### Mots clés
`SensorManager`, `SensorEventListener`, `onSensorChanged`, `TYPE_STEP_DETECTOR`, `LaunchedEffect`

### Exemple
_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.ACTIVITY_RECOGNITION" />
```
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity(), SensorEventListener {

    private lateinit var sensorManager: SensorManager
    private var stepSensor: Sensor? = null
    private val stepCount = mutableIntStateOf(0)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
        stepSensor = sensorManager.getDefaultSensor(Sensor.TYPE_STEP_DETECTOR)

        setContent {
            val permissionLauncher = rememberLauncherForActivityResult(
                ActivityResultContracts.RequestPermission()
            ) { }

            LaunchedEffect(Unit) {
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                    val permissionStatus = ContextCompat.checkSelfPermission(
                        this@MainActivity, Manifest.permission.ACTIVITY_RECOGNITION
                    )
                    if (permissionStatus != PackageManager.PERMISSION_GRANTED) {
                        permissionLauncher.launch(Manifest.permission.ACTIVITY_RECOGNITION)
                    }
                }
            }

            StepTrackerApp(
                stepCount = stepCount.intValue,
                isSensorAvailable = stepSensor != null
            )
        }
    }

    override fun onResume() {
        super.onResume()
        if (stepSensor != null) {
            sensorManager.registerListener(this, stepSensor, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_STEP_DETECTOR) {
            stepCount.value += 1
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) {}

    @Composable
    fun StepTrackerApp(stepCount: Int, isSensorAvailable: Boolean) {
        MaterialTheme {
            Surface(modifier = Modifier.fillMaxSize(), color = MaterialTheme.colorScheme.background) {
                Box(
                    contentAlignment = Alignment.Center,
                    modifier = Modifier.fillMaxSize()
                ) {
                    if (isSensorAvailable) {
                        Column(
                            horizontalAlignment = Alignment.CenterHorizontally,
                            verticalArrangement = Arrangement.Center
                        ) {
                            Text("Step Tracker", fontSize = 24.sp, color = MaterialTheme.colorScheme.primary)
                            Spacer(modifier = Modifier.height(16.dp))
                            Text("Steps: $stepCount", fontSize = 48.sp, color = MaterialTheme.colorScheme.onBackground)
                        }
                    } else {
                        Text(text = "Step detector sensor not available on this device.", fontSize = 18.sp, color = MaterialTheme.colorScheme.error)
                    }
                }
            }
        }
    }
}
```

### Explication
Ce code implémente une application de podomètre. `SensorManager` configure un capteur de pas (`Sensor.TYPE_STEP_DETECTOR`), écoute les événements de détection de pas et incrémente une variable `mutableIntStateOf` pour suivre le nombre de pas. Les permissions pour la reconnaissance d'activité sont demandées dynamiquement à partir d'Android 10 (API 29). L'écouteur de capteur est enregistré lorsque l'application reprend et désenregistré lorsqu'elle est mise en pause pour optimiser l'utilisation des ressources.

### Documentation
* https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion
* https://developer.android.com/develop/ui/compose/side-effects