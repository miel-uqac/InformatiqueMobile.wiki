### Mots clés
`rememberLauncherForActivityResult`, `ActivityResultContracts`, `TakePicturePreview`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MyPhotoApplicationTheme {
                PhotoCapture()
            }
        }
    }
}

@Composable
fun PhotoCapture() {
    var bitmap by remember { mutableStateOf<Bitmap?>(null) }

    val takePictureLauncher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.TakePicturePreview()
    ) { result: Bitmap? ->
        bitmap = result
    }

    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = androidx.compose.ui.Alignment.CenterHorizontally
    ) {
        Button(onClick = { takePictureLauncher.launch() }) {
            Text("Take Photo")
        }
        Spacer(modifier = Modifier.height(16.dp))
        bitmap?.let {
            Image(bitmap = it.asImageBitmap(), contentDescription = "Captured photo")
        }
    }
}
```

### Explication
La prise de photo repose sur `rememberLauncherForActivityResult`, qui initialise un lanceur d’activité appelant l’appareil photo et récupérant une image sous forme de `Bitmap`. Ce lanceur utilise `ActivityResultContracts.TakePicturePreview()`, qui ouvre la caméra et retourne l’aperçu de la photo sans nécessiter d’enregistrement. Lorsque l’utilisateur appuie sur le bouton, `launch()` est appelé, déclenchant la capture. Une fois la photo prise, le `Bitmap` est mis à jour et stocké dans l’état `bitmap`, permettant son affichage dynamique grâce à la recomposition de Jetpack Compose.

### Documentation
* https://developer.android.com/develop/ui/compose/libraries
* https://developer.android.com/training/basics/intents/result
* https://developer.android.com/reference/androidx/activity/result/contract/ActivityResultContracts