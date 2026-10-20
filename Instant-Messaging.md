### Mots clés
TODO

### Exemple
_build.gradle.kts (Project)_
```kotlin
id("com.google.gms.google-services") version "4.5.0" apply false
id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false
```

_build.gradle.kts (Module)_
```kotlin
plugins {
    id("com.google.gms.google-services")
    id("com.google.devtools.ksp")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:34.19.0"))
    implementation("com.google.firebase:firebase-auth")
    implementation("com.google.firebase:firebase-firestore")

    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.11.0")
    implementation("androidx.navigation:navigation-compose:2.10.2")
}
```

_AndroidManifest.xml_
```xml
<uses-permission android:name="android.permission.INTERNET" />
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

_AuthViewModel.kt_
```kotlin
data class AuthState(
    val email: String = "",
    val password: String = "",
    val isLoading: Boolean = false,
    val message: String? = null
)

class AuthViewModel(
    private val auth: FirebaseAuth = FirebaseAuth.getInstance()
) : ViewModel() {

    var state by mutableStateOf(AuthState())
        private set

    fun onEmailChange(value: String) {
        state = state.copy(email = value)
    }

    fun onPasswordChange(value: String) {
        state = state.copy(password = value)
    }

    fun login(onSuccess: () -> Unit) {
        if (state.isLoading) return
        state = state.copy(isLoading = true, message = null)
        auth.signInWithEmailAndPassword(state.email.trim(), state.password.trim())
            .addOnSuccessListener { result ->
                val user = result.user ?: return@addOnSuccessListener
                user.reload()
                    .addOnSuccessListener {
                        if (user.isEmailVerified) {
                            state = state.copy(isLoading = false)
                            onSuccess()
                        } else {
                            state = state.copy(
                                isLoading = false,
                                message = "Vérifiez votre boîte de courriels avant de vous connecter."
                            )
                        }
                    }
                    .addOnFailureListener { e ->
                        state = state.copy(isLoading = false, message = e.message)
                    }
            }
            .addOnFailureListener { e ->
                state = state.copy(isLoading = false, message = e.message)
            }
    }

    fun signUp() {
        if (state.isLoading) return
        state = state.copy(isLoading = true, message = null)
        auth.createUserWithEmailAndPassword(state.email.trim(), state.password.trim())
            .addOnSuccessListener { result ->
                result.user?.sendEmailVerification()
                state = state.copy(
                    isLoading = false,
                    message = "Courriel de vérification envoyé !"
                )
            }
            .addOnFailureListener { e ->
                state = state.copy(isLoading = false, message = e.message)
            }
    }
}
```

_LoginScreen.kt_
```kotlin
@Composable
fun LoginScreen(
    viewModel: AuthViewModel = viewModel(),
    onLoggedIn: () -> Unit = {}
) {
    val state = viewModel.state
    val context = LocalContext.current

    LaunchedEffect(state.message) {
        state.message?.let {
            Toast.makeText(context, it, Toast.LENGTH_LONG).show()
        }
    }

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        OutlinedTextField(
            value = state.email,
            onValueChange = viewModel::onEmailChange,
            label = { Text("Courriel") }
        )
        Spacer(Modifier.height(8.dp))
        OutlinedTextField(
            value = state.password,
            onValueChange = viewModel::onPasswordChange,
            label = { Text("Mot de passe") }
        )
        Spacer(Modifier.height(16.dp))

        Button(
            onClick = { viewModel.login(onLoggedIn) },
            enabled = !state.isLoading
        ) {
            if (state.isLoading) CircularProgressIndicator(Modifier.size(18.dp))
            else Text("Se connecter")
        }

        Spacer(Modifier.height(8.dp))

        OutlinedButton(
            onClick = { viewModel.signUp() },
            enabled = !state.isLoading
        ) {
            Text("Créer un compte")
        }
    }
}
```

_ChatViewModel_
```kotlin
data class Message(
    val text: String = "",
    val email: String = "",
    val timestamp: Long = 0L
)

class ChatViewModel(
    private val db: FirebaseFirestore = FirebaseFirestore.getInstance()
) : ViewModel() {

    var messages by mutableStateOf(listOf<Message>())
        private set
    var input by mutableStateOf("")

    init {
        db.collection("messages")
            .orderBy("timestamp", Query.Direction.ASCENDING)
            .limitToLast(32)
            .addSnapshotListener { snapshot, error ->
                if (error != null) { return@addSnapshotListener }
                messages = snapshot?.documents?.map {
                    Message(
                        text = it.getString("text") ?: "",
                        email = it.getString("email") ?: "",
                        timestamp = it.getLong("timestamp") ?: 0L
                    )
                } ?: emptyList()
            }
    }

    fun onInputChange(value: String) {
        input = value
    }

    fun send() {
        val text = input.trim()
        if (text.isEmpty()) return
        val email = FirebaseAuth.getInstance().currentUser?.email ?: "inconnu"
        db.collection("messages").add(
            mapOf(
                "text" to text,
                "email" to email,
                "timestamp" to System.currentTimeMillis()
            )
        )
        input = ""
    }
}
```

_ChatScreen.kt_
```kotlin
@Composable
fun ChatScreen(
    viewModel: ChatViewModel = viewModel(),
    onLogout: () -> Unit = {}
) {
    val listState = rememberLazyListState()

    // Défilement automatique vers le dernier message
    LaunchedEffect(viewModel.messages.size) {
        if (viewModel.messages.isNotEmpty()) {
            listState.animateScrollToItem(viewModel.messages.size - 1)
        }
    }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .imePadding()   // remonte le champ au-dessus du clavier
            .padding(16.dp)
    ) {
        Row(
            modifier = Modifier.fillMaxWidth(),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Text(
                "Conversation",
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.weight(1f)
            )
            OutlinedButton(onClick = onLogout) { Text("Déconnexion") }
        }
        Spacer(Modifier.height(8.dp))

        LazyColumn(
            state = listState,
            modifier = Modifier.weight(1f),
            verticalArrangement = Arrangement.spacedBy(8.dp)
        ) {
            items(viewModel.messages) { message ->
                Column {
                    Text(
                        message.email,
                        fontSize = 11.sp,
                        color = MaterialTheme.colorScheme.primary
                    )
                    Text(message.text)
                    Text(
                        SimpleDateFormat("HH:mm", Locale.getDefault())
                            .format(Date(message.timestamp)),
                        fontSize = 10.sp,
                        color = MaterialTheme.colorScheme.onSurfaceVariant
                    )
                }
            }
        }

        Row(
            modifier = Modifier.fillMaxWidth().padding(top = 8.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            OutlinedTextField(
                value = viewModel.input,
                onValueChange = viewModel::onInputChange,
                modifier = Modifier.weight(1f),
                placeholder = { Text("Votre message...") }
            )
            Spacer(Modifier.width(8.dp))
            Button(onClick = viewModel::send) { Text("Envoyer") }
        }
    }
}
```

_Firestore Rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /messages/{message} {
      allow read: if request.auth != null
                  && request.auth.token.email_verified == true;

      allow create: if request.auth != null
                    && request.auth.token.email_verified == true
                    && request.resource.data.email == request.auth.token.email
                    && request.resource.data.text is string
                    && request.resource.data.text.size() > 0
                    && request.resource.data.text.size() <= 2000;

      allow update, delete: if false;
    }
  }
}
```

### Explication
TODO

### Documentation
* TODO