### Mots clés
`MediaPlayer`, `onClick`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MySoundButtonApplicationTheme {
                Column(modifier = Modifier.fillMaxSize()) {
                    SoundButton("Play Sound 1", R.raw.cartoon_toy_whistle)
                    SoundButton("Play Sound 2", R.raw.fast_small_sweep_transition)
                }
            }
        }
    }
}

@Composable
fun SoundButton(text: String, soundResourceId: Int) {
    val context = LocalContext.current
    Button(onClick = {
        val mediaPlayer = MediaPlayer.create(context, soundResourceId)
        mediaPlayer.setOnCompletionListener { it.release() }
        mediaPlayer.start()
    }) {
        Text(text)
    }
}
```

### Explication
Cette application affiche deux boutons d'un même composant, mais chacun joue un son différent lorsqu'il est cliqué. Les fichiers (ressources) audio sont placés dans le dossier `res/raw`. Le bouton utilise `MediaPlayer` pour lire le son associé lors de l'interaction (`onClick`).

### Documentation
* https://developer.android.com/media/platform/mediaplayer