### Mots clés
`Animatable`, `animateTo`, `Random`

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
Ce code crée un carré rouge qui se déplace aléatoirement. La position du carré est animée grâce à `Animatable` et la fonction `animateTo`, qui permet d’interpoler de façon fluide entre deux positions cibles sur des durées définies avec `tween`. Les nouvelles positions cibles sont générées aléatoirement avec `Random`, en tenant compte des dimensions du parent, récupérées dynamiquement à l’aide de `onGloballyPositioned`, pour garantir que les mouvements du carré s’adaptent à la taille de l’écran ou du conteneur. Une boucle infinie dans `LaunchedEffect` génère ces positions aléatoires tout en respectant un délai entre les animations, assurant un déplacement continu et harmonieux. La taille et la position du carré sont ajustées pour éviter qu'il ne sorte des limites visibles.

### Documentation
* https://developer.android.com/develop/ui/compose/animation/quick-guide