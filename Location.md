### Mots clés
`Service`, `Foreground`

### Exemple
_build.gradle.kts (Module)_
```kotlin
implementation("androidx.datastore:datastore-preferences:1.1.4")
```

_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<application>
    ...
    <service
        android:name=".LocationService"
        android:foregroundServiceType="location"
        android:exported="false" />
</application>
```

_MainActivity.kt_
```kotlin
val Context.dataStore by preferencesDataStore(name = "location_prefs")

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
                LocationScreen(this)
        }
    }
}

@Composable
fun LocationScreen(context: Context) {
    val serviceIntent = remember { Intent(context, LocationService::class.java) }
    var isServiceRunning by remember { mutableStateOf(false) }

    val latitudeFlow = context.dataStore.data.map { prefs ->
        prefs[doublePreferencesKey("latitude")] ?: 0.0
    }
    val longitudeFlow = context.dataStore.data.map { prefs ->
        prefs[doublePreferencesKey("longitude")] ?: 0.0
    }

    val latitude by latitudeFlow.collectAsState(initial = 0.0)
    val longitude by longitudeFlow.collectAsState(initial = 0.0)

    val permissionLauncher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.RequestPermission(),
        onResult = { granted ->
            if (granted) {
                context.startService(serviceIntent)
                isServiceRunning = true
            }
        }
    )

    Column(modifier = Modifier.fillMaxSize().padding(16.dp)) {
        Text("Latitude: $latitude", style = MaterialTheme.typography.bodyLarge)
        Text("Longitude: $longitude", style = MaterialTheme.typography.bodyLarge)

        Button(onClick = {
            if (ContextCompat.checkSelfPermission(context, android.Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
                context.startService(serviceIntent)
                isServiceRunning = true
            } else {
                permissionLauncher.launch(android.Manifest.permission.ACCESS_FINE_LOCATION)
            }
        }) {
            Text("Start Location Service")
        }

        Button(onClick = {
            context.stopService(serviceIntent)
            isServiceRunning = false
        }, enabled = isServiceRunning) {
            Text("Stop Location Service")
        }
    }
}

class LocationService : LifecycleService() {
    private lateinit var fusedLocationClient: FusedLocationProviderClient
    private lateinit var locationRequest: LocationRequest
    private val locationCallback = object : LocationCallback() {
        override fun onLocationResult(locationResult: LocationResult) {
            locationResult.locations.lastOrNull()?.let { location ->
                Log.d("LocationService", "Lat: ${location.latitude} }, Lng: ${location.longitude}")
                saveLocation(location.latitude, location.longitude)
            }
        }
    }

    override fun onCreate() {
        super.onCreate()
        fusedLocationClient = LocationServices.getFusedLocationProviderClient(this)
        locationRequest = LocationRequest.Builder(500).setPriority(Priority.PRIORITY_HIGH_ACCURACY).build()
        startForeground(1, createNotification())
        requestLocationUpdates()
    }

    private fun requestLocationUpdates() {
        if (ActivityCompat.checkSelfPermission(this, android.Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            fusedLocationClient.requestLocationUpdates(locationRequest, locationCallback, mainLooper)
        }
    }

    private fun createNotification(): Notification {
        val channelId = "location_channel"
        val notificationManager = getSystemService(NotificationManager::class.java)

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val channel = NotificationChannel(channelId,"Location Service", NotificationManager.IMPORTANCE_LOW)
            notificationManager.createNotificationChannel(channel)

            return Notification.Builder(this, channelId)
                .setContentTitle("Tracking Location")
                .setSmallIcon(android.R.drawable.ic_menu_mylocation)
                .build()
        } else {
            return Notification.Builder(this)
                .setContentTitle("Tracking Location")
                .setSmallIcon(android.R.drawable.ic_menu_mylocation)
                .build()
        }
    }

    private fun saveLocation(lat: Double, lng: Double) {
        runBlocking {
            applicationContext.dataStore.edit { prefs ->
                prefs[doublePreferencesKey("latitude")] = lat
                prefs[doublePreferencesKey("longitude")] = lng
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        fusedLocationClient.removeLocationUpdates(locationCallback)
    }
}
```

### Explication
Ce programme utilise un service au premier plan (Foreground) pour suivre en temps réel la position géographique de l'appareil grâce aux API de localisation de Google. Le service recueille régulièrement la latitude et la longitude et les enregistre dans une `Preference DataStore`. L'application affiche ensuite ces informations en temps réel puis inclut également des mécanismes pour (1) demander les autorisations nécessaires à la personne utilisatrice et (2) démarrer/arrêter le service de localisation.

### Documentation
* https://developer.android.com/develop/sensors-and-location/location