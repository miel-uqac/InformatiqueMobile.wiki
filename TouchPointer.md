### Mots clés
TODO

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
TODO

### Documentation
TODO
