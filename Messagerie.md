### Mots clés
TODO

### Exemple
_build.gradle.kts (Module)_
```kotlin
implementation(platform("com.google.firebase:firebase-bom:34.19.0"))
implementation("com.google.firebase:firebase-auth")
implementation("com.google.firebase:firebase-firestore")

implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.11.0")
implementation("androidx.navigation:navigation-compose:2.10.2")
```

_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MyAuthApplicationTheme {
                Scaffold { innerPadding ->
                    Box(Modifier.padding(innerPadding).fillMaxSize()) {
                        App()
                    }
                }
            }
        }
    }
}

@Composable
fun App() {
    val navController = rememberNavController()
    val auth = FirebaseAuth.getInstance()

    val startDestination = if (auth.currentUser != null) "chat" else "login"

    NavHost(navController = navController, startDestination = startDestination) {
        composable("login") {
            LoginScreen(
                onLoggedIn = {
                    navController.navigate("chat") {
                        popUpTo("login") { inclusive = true }
                    }
                }
            )
        }
        composable("chat") {
            ChatScreen(
                onLogout = {
                    auth.signOut()
                    navController.navigate("login") {
                        popUpTo("chat") { inclusive = true }
                    }
                }
            )
        }
    }
}
```

### Explication
TODO

### Documentation
* TODO