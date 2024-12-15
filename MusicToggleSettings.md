### Mots clés
`Switch`, `MediaPlayer`, `Datastore`

### Exemple
_build.gradle.kts (Module)_
```kotlin
implementation("androidx.datastore:datastore-preferences:1.1.1")
```

_MainActivity.kt_
```kotlin
val Context.dataStore: DataStore<Preferences> by preferencesDataStore(name = "settings")

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val mediaPlayer = MediaPlayer.create(this, R.raw.tell_me_the_truth)

        setContent {
            MyMusicToggleApplicationTheme {
                val scope = rememberCoroutineScope()

                var isPlaying by remember { mutableStateOf(false) }
                LaunchedEffect(Unit) {
                    isPlaying = runBlocking { getMusicToggleState() }
                }

                MusicToggleUI(
                    isPlaying = isPlaying,
                    onToggleChange = { isOn ->
                        isPlaying = isOn
                        if (isOn) {
                            mediaPlayer.start()
                        } else {
                            mediaPlayer.pause()
                        }
                        scope.launch {
                            saveMusicToggleState(isOn)
                        }
                    }
                )
            }
        }
    }

    private suspend fun getMusicToggleState(): Boolean {
        val toggleKey = booleanPreferencesKey("music_toggle")
        val preferences = dataStore.data.first()
        return preferences[toggleKey] ?: false
    }

    private suspend fun saveMusicToggleState(isOn: Boolean) {
        val toggleKey = booleanPreferencesKey("music_toggle")
        dataStore.edit { preferences ->
            preferences[toggleKey] = isOn
        }
    }
}

@Composable
fun MusicToggleUI(
    isPlaying: Boolean,
    onToggleChange: (Boolean) -> Unit
) {
    Surface(modifier = Modifier.fillMaxSize(), color = MaterialTheme.colorScheme.background) {
        Column(
            modifier = Modifier.fillMaxSize(),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(text = if (isPlaying) "Music is Playing" else "Music is Paused")
            Spacer(modifier = Modifier.height(16.dp))
            Switch(
                checked = isPlaying,
                onCheckedChange = { onToggleChange(it) }
            )
        }
    }
}
```

### Explication
Cette application illustre l'utilisation de Datastore pour la gestion persistante de l'état. Le délégué `preferencesDataStore` configure Datastore, où la fonction `getMusicToggleState()` lit l'état enregistré et `saveMusicToggleState()` le met à jour. La fonction `MusicToggleUI` offre un interrupteur pour activer ou désactiver la lecture musicale, tandis que le `MediaPlayer` d'Android gère l'audio (lecture d'un fichier audio dans le dossier `res/raw`). 

### Documentation
* https://developer.android.com/develop/ui/compose/components/switch
* https://developer.android.com/media/platform/mediaplayer
* https://developer.android.com/topic/libraries/architecture/datastore