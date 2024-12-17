### Mots clés
`MediaPlayer`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {

    private var mediaPlayer: MediaPlayer? = null
    private var lastPlaybackPosition = 0

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        mediaPlayer = MediaPlayer.create(this, R.raw.tell_me_the_truth_denys_brodovskyi)

        setContent {
            MyMusicApplicationTheme {
                var isPlaying by remember { mutableStateOf(true) }

                MusicPlayerUI(
                    isPlaying = isPlaying,
                    onPlayPauseToggle = {
                        isPlaying = !isPlaying
                        if (isPlaying) {
                            mediaPlayer?.start()
                        } else {
                            mediaPlayer?.pause()
                        }
                    }
                )
            }
        }
    }

    override fun onPause() {
        super.onPause()
        if (mediaPlayer?.isPlaying == true) {
            lastPlaybackPosition = mediaPlayer?.currentPosition ?: 0
            mediaPlayer?.pause()
        }
    }

    override fun onResume() {
        super.onResume()
        mediaPlayer?.seekTo(lastPlaybackPosition)
        if (mediaPlayer?.isPlaying == false) {
            mediaPlayer?.start()
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        mediaPlayer?.release()
        mediaPlayer = null
    }
}

@Composable
fun MusicPlayerUI(isPlaying: Boolean, onPlayPauseToggle: () -> Unit) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text(text = if (isPlaying) "Music is playing" else "Music is paused")
        Button(onClick = onPlayPauseToggle, modifier = Modifier.padding(top = 16.dp)) {
            Text(text = if (isPlaying) "Pause" else "Play")
        }
    }
}
```

### Explication
Cette application est composée d’une interface simple permettant de contrôler la lecture d'une musique. Un bouton permet de lancer ou de mettre en pause la musique, et l'état actuel (lecture ou pause) est affiché à l'écran. Lorsque l'application passe en arrière-plan, la musique est automatiquement mise en pause et reprend là où elle s'était arrêtée lorsque l'application revient au premier plan. Le lecteur audio est géré grâce à `MediaPlayer`, et l'état de lecture est synchronisé avec le cycle de vie de l'application.

### Documentation
* https://developer.android.com/media/platform/mediaplayer