### Mots clés
`SensorManager`, `SensorEventListener`, `onSensorChanged`, `TYPE_LIGHT`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity(), SensorEventListener {

    private lateinit var sensorManager: SensorManager
    private var lightSensor: Sensor? = null
    private var _lightLevel = mutableFloatStateOf(0f)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        lightSensor = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT)

        setContent {
            MyLightSensorApplicationTheme {
                LightSensorScreen(lightLevel = _lightLevel.floatValue)
            }
        }
    }

    override fun onResume() {
        super.onResume()
        lightSensor?.also {
            sensorManager.registerListener(this, it, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this)
    }

    override fun onSensorChanged(event: SensorEvent?) {
        if (event?.sensor?.type == Sensor.TYPE_LIGHT) {
            _lightLevel.floatValue = event.values[0]
        }
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) { }
}

@Composable
fun LightSensorScreen(lightLevel: Float) {
    Surface(
        modifier = Modifier.fillMaxSize(),
        color = MaterialTheme.colorScheme.background
    ) {
        Column(
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center,
            modifier = Modifier.padding(16.dp)
        ) {
            Text(
                text = "Ambient Light Sensor",
                style = MaterialTheme.typography.headlineSmall
            )
            Spacer(modifier = Modifier.height(16.dp))
            Text(
                text = "Light level: $lightLevel lx",
                style = MaterialTheme.typography.bodyLarge
            )
        }
    }
}
```

### Explication
L'application affiche en temps réel les données du capteur de lumière ambiante (`Sensor.TYPE_LIGHT`). Elle utilise un `SensorManager` pour accéder au capteur et met à jour une valeur mutable (`mutableStateOf`) chaque fois qu'un événement est détecté. La fonction composable `LightSensorScreen` affiche ces données sous forme de texte, et les méthodes `onResume` et `onPause` assurent une gestion efficace du capteur en enregistrant et désenregistrant l'écouteur selon le cycle de vie de l'activité.

### Documentation
* https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview