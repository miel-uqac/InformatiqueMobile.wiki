### Mots clés
`MediaStore`, `ContentObserver`, `LaunchedEffect`

### Exemple
_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyScreenshotApplicationTheme {
                ScreenshotDetectionApp()
            }
        }
    }
}

@Composable
fun ScreenshotDetectionApp() {
    val context = LocalContext.current
    val handler = Handler(Looper.getMainLooper())
    var isScreenshotTaken by remember { mutableStateOf(false) }

    val registerObserver = {
        val observer = object : ContentObserver(handler) {
            override fun onChange(selfChange: Boolean, uri: Uri?) {
                super.onChange(selfChange, uri)
                isScreenshotTaken = true
            }
        }
        context.contentResolver.registerContentObserver(
            MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
            true,
            observer
        )
    }

    LaunchedEffect(Unit) {
        ActivityCompat.requestPermissions(
            (context as ComponentActivity),
            arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE),
            100
        )
        registerObserver()
    }

    Column {
        Text(
            if (isScreenshotTaken) "Screenshot has been taken!" else "No screenshot detected yet"
        )
    }
}
```

### Explication
Cette application détecte les captures d'écran en utilisant un `ContentObserver` qui surveille les changements dans la base de données des images (`MediaStore.Images.Media.EXTERNAL_CONTENT_URI`). Lorsqu'une image est ajoutée (par exemple, lors d'une capture d'écran), la méthode `onChange` est déclenchée, mettant à jour une variable `isScreenshotTaken` à `true`. L'application demande d'abord la permission de lire le stockage externe (dans le `LaunchedEffect`), puis affiche un message en fonction de l'état de cette variable, indiquant si une capture d'écran a été prise ou non.

### Documentation
* https://developer.android.com/training/data-storage/shared/media
* https://developer.android.com/reference/android/database/ContentObserver
* https://developer.android.com/develop/ui/compose/side-effects