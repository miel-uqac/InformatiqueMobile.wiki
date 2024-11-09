### Mots clés
TODO

### Exemple
_AndroidManifest.xml_
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

    <application>
        ...
    </application>

</manifest>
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
TODO
### Documentation
TODO