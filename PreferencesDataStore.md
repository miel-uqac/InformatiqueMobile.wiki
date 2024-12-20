### Exemple
_build.gradle.kts (Module)_
```kotlin
implementation("androidx.datastore:datastore-preferences:1.1.1")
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
Ce code illustre l'utilisation de **Preference DataStore**, une clé de préférence `username` est définie avec `stringPreferencesKey`, et l'écriture des données est effectuée de manière asynchrone à l'aide de `scope.launch` pour exécuter une coroutine qui appelle `dataStore.edit`. La lecture des données est également asynchrone et réactive grâce à un flux observé via `collectAsState`, permettant une mise à jour automatique de l'interface utilisateur en cas de changement.

### Documentation
* https://developer.android.com/topic/libraries/architecture/datastore