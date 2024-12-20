### Mots clés
`AwaitPointerEvent`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyTouchPointerApplicationTheme {
                Surface(modifier = Modifier.fillMaxSize(), color = MaterialTheme.colorScheme.background) {
                    FingerTouchDisplay()
                }
            }
        }
    }
}

@Composable
fun FingerTouchDisplay() {
    val fingerCount = remember { mutableIntStateOf(0) }
    val fingerPositions = remember { mutableStateOf<List<Offset>>(emptyList()) }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .pointerInput(Unit) {
                awaitPointerEventScope {
                    while (true) {
                        val event = awaitPointerEvent()
                        val touches = event.changes.filter { it.pressed }

                        fingerCount.intValue = touches.size
                        fingerPositions.value = touches.map { it.position }
                    }
                }
            }
    ) {
        Column {
            Text(text = "Number of fingers: ${fingerCount.intValue}")
            fingerPositions.value.forEachIndexed { index, offset ->
                Text(text = "Finger ${index + 1}: X=${offset.x}, Y=${offset.y}")
            }
        }
    }
}
```

### Explication
Le code détecte les touches tactiles sur l'écran en utilisant la fonction `pointerInput` pour écouter les événements tactiles dans un bloc `awaitPointerEventScope`. À chaque événement, il filtre les touches actives (`it.pressed`) et met à jour le nombre de doigts (`fingerCount.intValue`) et leurs positions (`fingerPositions.value`) en fonction des changements détectés. Les positions des doigts sont extraites de `event.changes`, qui contient des informations sur chaque touche individuelle, et sont affichées en temps réel dans l'interface via des éléments `Text`.

### Documentation
* https://developer.android.com/develop/ui/compose/touch-input/pointer-input
