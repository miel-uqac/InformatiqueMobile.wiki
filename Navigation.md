### Mots clés
`navController`, `rememberNavController()`, `startDestination`, `composable()`, `navigate()`, `popBackStack()`, `enterTransition`, `exitTransition`, `popEnterTransition`, `popExitTransition`

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MyNavigationApplicationTheme {
                MonApplication()
            }
        }
    }
}

@Composable
fun MonApplication() {
    val navController = rememberNavController()

    NavHost(
        navController = navController,
        startDestination = "accueil",
        // Pour enlever le fondu à chaque changement d'écran
        /*
        enterTransition = { EnterTransition.None },
        exitTransition = { ExitTransition.None },
        */
        // Pour avoir un effet de glissement entre les écrans
        /*
        enterTransition = {
            slideInHorizontally { it }
        },
        exitTransition = {
            slideOutHorizontally { -it }
        },
        popEnterTransition = {
            slideInHorizontally { -it }
        },
        popExitTransition = {
            slideOutHorizontally { it }
        }
        */
    ) {
        composable("accueil") {
            AccueilScreen(
                onNavigate = {
                    navController.navigate("deuxieme")
                }
            )
        }
        composable("deuxieme") {
            DeuxiemeScreen(
                onNavigate = {
                    navController.navigate("troisieme")
                },
                onBack = {
                    navController.popBackStack()
                }
            )
        }
        composable("troisieme") {
            TroisiemeScreen(
                onBack = {
                    navController.popBackStack()
                }
            )
        }
    }
}

@Composable
fun AccueilScreen(onNavigate: () -> Unit) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("Bienvenue !")
        Spacer(modifier = Modifier.height(20.dp))
        Button(onClick = onNavigate) {
            Text("Aller à l'écran 2")
        }
    }
}

@Composable
fun DeuxiemeScreen(
    onNavigate: () -> Unit,
    onBack: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("Deuxième écran")
        Spacer(modifier = Modifier.height(20.dp))
        Button(onClick = onNavigate) {
            Text("Aller à l'écran 3")
        }
        Button(onClick = onBack) {
            Text("Retour")
        }
    }
}

@Composable
fun TroisiemeScreen(onBack: () -> Unit) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text("Troisième écran")
        Spacer(modifier = Modifier.height(20.dp))
        Button(onClick = onBack) {
            Text("Retour")
        }
    }
}
```

### Explication
Ce programme utilise **Navigation Compose** pour gérer la navigation entre trois écrans (_destinations_) à l'aide d'un `NavController`, qui contrôle les déplacements, et d'un `NavHost`, qui héberge les différents écrans déclarés avec `composable()`. La navigation s'effectue avec `navigate()` pour passer à un autre écran et `popBackStack()` pour revenir à l'écran précédent.

### Documentation
* https://developer.android.com/guide/navigation