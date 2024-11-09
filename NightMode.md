### Mots clés
`configuration`, `remember`, `rememberSaveable` 

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MyNightApplicationTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    NightModeDetector()
                }
            }
        }
    }
}

@Composable
fun NightModeDetector() {
    val configuration = LocalConfiguration.current
    val initialNightMode = rememberSaveable (configuration) {
        configuration.uiMode and Configuration.UI_MODE_NIGHT_MASK == Configuration.UI_MODE_NIGHT_YES
    }
    val currentNightMode = remember (configuration) {
        configuration.uiMode and Configuration.UI_MODE_NIGHT_MASK == Configuration.UI_MODE_NIGHT_YES
    }

    Box(
        modifier = Modifier.fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        Text(
            text = if (currentNightMode != initialNightMode) "Well done, you changed the night mode" else "Well the game just started..."
        )
    }
}
```

### Explication
Lorsque le thème de l'application change, que ce soit via le paramètre système ou AppCompat, elle déclenche une modification de la configuration [uiMode](https://developer.android.com/reference/android/content/res/Configuration?hl=fr#uiMode). Cela signifie que les activités sont automatiquement recréées.

Bien que `remember` vous aide à conserver l'état lors des recompositions, l'état n'est pas conservé en cas de modification de la configuration. Pour cela, vous devez utiliser `rememberSaveable`.

### Documentation
* https://developer.android.com/develop/ui/views/theming/darktheme
* https://developer.android.com/develop/ui/compose/state