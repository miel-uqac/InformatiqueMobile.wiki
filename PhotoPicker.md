### Mots clés
`ActivityResultContracts.GetContent`, `MediaStore`, `ContentResolver`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            SimplePhotoPicker()
        }
    }
}

@Composable
fun SimplePhotoPicker() {
    val context = LocalContext.current
    var bitmap by remember { mutableStateOf<Bitmap?>(null) }

    val launcher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.GetContent()
    ) { uri: Uri? ->
        uri?.let {
            val inputStream = context.contentResolver.openInputStream(uri)
            bitmap = MediaStore.Images.Media.getBitmap(context.contentResolver, uri)
        }
    }

    Surface(
        modifier = Modifier
            .fillMaxSize()
            .windowInsetsPadding(WindowInsets.statusBars)
            .padding(16.dp)
    ) {
        Column(verticalArrangement = Arrangement.spacedBy(16.dp)) {
            Button(onClick = { launcher.launch("image/*") }) {
                Text("Select a Photo")
            }

            bitmap?.let {
                Image(
                    bitmap = it.asImageBitmap(),
                    contentDescription = "Selected image",
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(300.dp)
                )
            }
        }
    }
}
```

### Explication
Cette application permet de choisir une image depuis l'appareil en utilisant un sélecteur de fichiers du système sans nécessiter de permissions particulières. Le sélecteur est lancé grâce à `ActivityResultContracts.GetContent`. Une fois l'image choisie, l'application la charge sous forme de Bitmap à l'aide du `ContentResolver` du système, puis l'affiche à l'écran. 

### Documentation
* https://developer.android.com/media/platform/mediaplayer/resolver