### Mots clés
TODO

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MovingSquareCanvasTheme {
                MovingSquareApp()
            }
        }
    }
}

@Composable
fun MovingSquareApp() {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color.White)
    ) {
        SmoothMovingSquare(333, 100)
    }
}

@Composable
fun SmoothMovingSquare(duration: Long, squareSize: Int) {
    val scope = rememberCoroutineScope()
    val positionX = remember { Animatable(0f) }
    val positionY = remember { Animatable(0f) }
    var parentSize by remember { mutableStateOf(IntSize(0, 0)) }

    LaunchedEffect(parentSize) {
        while (parentSize.width > 0 && parentSize.height > 0) {
            val targetX = Random.nextFloat() * (parentSize.width - squareSize)
            val targetY = Random.nextFloat() * (parentSize.height - squareSize)

            scope.launch {
                positionX.animateTo(targetX, animationSpec = tween(durationMillis = duration.toInt()))
            }
            scope.launch {
                positionY.animateTo(targetY, animationSpec = tween(durationMillis = duration.toInt()))
            }

            delay(duration)
        }
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .onGloballyPositioned { coordinates ->
                parentSize = coordinates.size
            }
    ) {
        Canvas(modifier = Modifier.fillMaxSize()) {
            drawRect(
                color = Color.Red,
                topLeft = Offset(positionX.value, positionY.value),
                size = androidx.compose.ui.geometry.Size(squareSize.toFloat(), squareSize.toFloat())
            )
        }
    }
}
```

### Explication
TODO

### Documentation
TODO