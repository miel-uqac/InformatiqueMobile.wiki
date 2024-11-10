### Mots clés
TODO

### Exemple
_build.gradle.kts (Module)_
```kotlin
dependencies {
    // ...

    implementation("androidx.datastore:datastore-preferences:1.1.1")
}
```

_MainActivity.kt_
```kotlin
private val Context.dataStore by preferencesDataStore("user_prefs")

class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyPreferencesDatastoreApplicationTheme {
                DataStoreApp()
            }
        }
    }
}

@Composable
fun DataStoreApp() {
    val context = LocalContext.current
    val scope = rememberCoroutineScope()
    val usernameKey = stringPreferencesKey("username")
    var username by remember { mutableStateOf("") }

    val dataStore = context.dataStore
    val savedUsername = dataStore.data.map { preferences ->
        preferences[usernameKey] ?: ""
    }.collectAsState(initial = "")

    Column(
        modifier = Modifier.fillMaxSize().padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        TextField(
            value = username,
            onValueChange = { username = it },
            label = { Text("Enter Username") },
            modifier = Modifier.fillMaxWidth()
        )
        Button(
            onClick = {
                scope.launch {
                    dataStore.edit { preferences ->
                        preferences[usernameKey] = username
                    }
                }
            },
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Save")
        }
        Text("Saved Username: ${savedUsername.value}")
    }
}
```

### Explication
TODO

### Documentation
TODO