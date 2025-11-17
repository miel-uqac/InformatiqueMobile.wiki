### Exemple
_build.gradle.kts (Module)_
```kotlin
implementation("com.squareup.retrofit2:retrofit:3.0.0")
implementation("com.squareup.retrofit2:converter-gson:3.0.0")

implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.9.4")
```

_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

_MainActivity.kt_
```kotlin
data class CatFact(
    val fact: String,
    val length: Int
)

interface CatApi {
    @GET("fact")
    suspend fun getRandomFact(): CatFact
}

object ApiClient {
    val api: CatApi by lazy {
        Retrofit.Builder()
            .baseUrl("https://catfact.ninja/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(CatApi::class.java)
    }
}

class CatViewModel : ViewModel() {
    private val _fact = mutableStateOf<CatFact?>(null)
    val fact: State<CatFact?> = _fact

    fun loadFact() {
        viewModelScope.launch {
            _fact.value = ApiClient.api.getRandomFact()
        }
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            val vm: CatViewModel = viewModel()
            LaunchedEffect(Unit) {
                vm.loadFact()
            }
            CatScreen(vm)
        }
    }
}

@Composable
fun CatScreen(vm: CatViewModel) {
    val fact = vm.fact.value
    Column (modifier = Modifier.statusBarsPadding().padding(16.dp)) {
        Button(onClick = { vm.loadFact() }) {
            Text("Another fact")
        }
        Spacer(Modifier.height(16.dp))
        if (fact == null) {
            Text("Loading...")
        } else {
            Text(fact.fact)
        }
    }
}
```
**Ici, tout le code est réuni dans MainActivity pour faciliter l’apprentissage, mais il est fortement recommandé de le répartir dans plusieurs fichiers distincts.**


### Explication
D’abord une classe `CatFact` est défini pour représenter les données reçues de l’API, puis une interface `CatApi` décrit l’appel HTTP que **Retrofit** doit effectuer. L’objet `ApiClient` configure Retrofit avec l’URL de base et le convertisseur JSON, créant ainsi une instance de l’API. Le `CatViewModel` utilise `viewModelScope` et des coroutines pour appeler Retrofit de façon asynchrone et stocker le résultat dans un `mutableStateOf`, ce qui permet à l’interface Compose de se mettre à jour automatiquement. Dans `MainActivity`, on crée le **ViewModel** et on charge une première donnée dès l’ouverture de l’application. Enfin, la fonction `CatScreen` affiche un bouton pour récupérer un nouveau fait (_fact_) et montre soit un message de chargement, soit la phrase retournée par l’API.


### Documentation
* https://github.com/square/retrofit
* https://catfact.ninja