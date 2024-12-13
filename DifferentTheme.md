### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyApplicationTheme {
                MainScreen()
            }
        }
    }
}

@Composable
fun MainScreen() {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text("This is the main theme", style = MaterialTheme.typography.headlineMedium)

        CustomTheme {
            DifferentThemeComposable()
        }
    }
}

@Composable
fun DifferentThemeComposable() {
    Surface(
        color = MaterialTheme.colorScheme.primary,
        modifier = Modifier
            .fillMaxWidth()
            .padding(16.dp)
    ) {
        Text(
            "This composable uses a different theme",
            style = MaterialTheme.typography.bodyLarge,
            modifier = Modifier.padding(16.dp)
        )
    }
}
```
_CustomTheme.kt_
```kotlin
private val CustomColors = darkColorScheme(
    primary = Color(0xFFFF5722),
    secondary = Color(0xFFFFC107),
    background = Color(0xFF121212),
    surface = Color(0xFF1F1F1F),
    onPrimary = Color(0xFF000000),
    onSecondary = Color(0xFF000000),
    onBackground = Color(0xFFFFFFFF),
    onSurface = Color(0xFFFFFFFF)
)

@Composable
fun CustomTheme(content: @Composable () -> Unit) {
    MaterialTheme(
        colorScheme = CustomColors,
        typography = Typography,
        content = content
    )
}
```
### Explication
* _CustomTheme.kt_ : Définit un thème personnalisé avec des couleurs différentes.
* _MainActivity.kt_ : L'écran principal utilise `MyApplicationTheme` pour l'ensemble de l'application, mais bascule vers le `CustomTheme` pour le composable `DifferentThemeComposable`.

### Documentation et Exercice(s)
* https://developer.android.com/develop/ui/compose/designsystems
* https://developer.android.com/codelabs/basic-android-kotlin-compose-material-theming