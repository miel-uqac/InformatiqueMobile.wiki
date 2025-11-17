### Exemple
_build.gradle.kts (Module)_
```kotlin
implementation("com.squareup.retrofit2:retrofit:3.0.0")
implementation("com.squareup.retrofit2:converter-gson:3.0.0")
```

_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

_MainActivity.kt_
```kotlin
data class WeatherResponse(
    val current: CurrentWeather
)

data class CurrentWeather(
    val temperature_2m: Double,
    val wind_speed_10m: Double,
)

interface WeatherApi {
    @GET("v1/forecast")
    suspend fun getWeather(
        @Query("latitude") lat: Double,
        @Query("longitude") lon: Double,
        @Query("current") current: String = "temperature_2m,wind_speed_10m"
    ): WeatherResponse
}

object ApiClient {
    val api: WeatherApi by lazy {
        Retrofit.Builder()
            .baseUrl("https://api.open-meteo.com/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(WeatherApi::class.java)
    }
}

class MainActivity : ComponentActivity() {

    private var weatherState = mutableStateOf<WeatherResponse?>(null)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            WeatherScreen(
                weather = weatherState.value,
                onReload = { loadWeather(48.4168, -71.0657) }
            )
        }
    }

    private fun loadWeather(lat: Double, lon: Double) {
        lifecycleScope.launch {
            try {
                val result = ApiClient.api.getWeather(lat, lon)
                weatherState.value = result
            } catch (e: Exception) {
                // ignore les erreurs par simplification
            }
        }
    }
}

@Composable
fun WeatherScreen(
    weather: WeatherResponse?,
    onReload: () -> Unit
) {
    Column(
        modifier = Modifier
            .statusBarsPadding()
            .padding(16.dp)
    ) {
        Button(onClick = onReload) {
            Text("Get weather")
        }
        Spacer(Modifier.height(16.dp))
        when {
            weather != null -> {
                Text("Temperature: ${weather.current.temperature_2m} °C")
                Text("Wind speed: ${weather.current.wind_speed_10m} km/h")
            }
            else -> Text("No data")
        }
    }
}
```


### Explication
Utilisation de **Retrofit** pour appeler une API météo : les classes `WeatherResponse` et `CurrentWeather` décrivent la structure des données renvoyées par l’API, l’interface `WeatherApi` définit une fonction suspendue avec des paramètres dynamiques (latitude, longitude) pour effectuer la requête HTTP, et `ApiClient` crée une instance Retrofit configurée avec l’URL de base. Dans l’activité, une coroutine appelle cette fonction de manière asynchrone et stocke la réponse dans un état Compose, puis l’interface `WeatherScreen` affiche les données météo et permet de relancer la requête avec un simple bouton.


### Documentation
* https://github.com/square/retrofit
* https://open-meteo.com