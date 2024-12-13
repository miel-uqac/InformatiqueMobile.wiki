### Mots clés
`SensorEventListener`, `onSensorChanged`, `TYPE_ACCELEROMETER`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity(), SensorEventListener {

    private lateinit var sensorManager: SensorManager
    private var accelerometer: Sensor? = null

    private var _xValue by mutableFloatStateOf(0f)
    private var _yValue by mutableFloatStateOf(0f)
    private var _zValue by mutableFloatStateOf(0f)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        sensorManager = getSystemService(SENSOR_SERVICE) as SensorManager
        accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

        setContent {
            MyAccelerometerApplicationTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    AccelerometerValuesDisplay(_xValue, _yValue, _zValue)
                }
            }
        }
    }

    override fun onResume() {
        super.onResume()
        accelerometer?.let {
            sensorManager.registerListener(this, it, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_ACCELEROMETER) {
            _xValue = event.values[0]
            _yValue = event.values[1]
            _zValue = event.values[2]
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) { }
}

@Composable
fun AccelerometerValuesDisplay(xValue: Float, yValue: Float, zValue: Float) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Accelerometer Values", style = MaterialTheme.typography.titleLarge)
        Spacer(modifier = Modifier.height(20.dp))
        Text(text = "X: $xValue")
        Text(text = "Y: $yValue")
        Text(text = "Z: $zValue")
    }
}
```

### Explication
La gestion de l'accéléromètre se fait à travers la classe `SensorManager` et l'implémentation de l'interface `SensorEventListener`. Les valeurs des axes X, Y et Z sont mises à jour en temps réel grâce à des états réactifs (`mutableFloatStateOf`), ce qui déclenche automatiquement la recomposition de l'interface lorsque les valeurs changent. De plus, le cycle de vie est respecté en enregistrant le capteur dans `onResume` et en le désenregistrant dans `onPause`, garantissant une gestion efficace des ressources.

### Documentation
* https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion