### Mots clés
TODO

### Exemple
_build.gradle.kts (Project)_
```kotlin
plugins {
    // ...

    id("com.google.protobuf") version "0.9.4" apply false
}
```

_build.gradle.kts (Module)_
```kotlin
dependencies {
    // ...

    implementation("androidx.datastore:datastore:1.1.1")
    implementation("com.google.protobuf:protobuf-javalite:3.18.0")
    implementation("com.google.protobuf:protobuf-kotlin-lite:3.18.0")
}

protobuf {
    protoc {
        artifact = "com.google.protobuf:protoc:3.21.7"
    }
    generateProtoTasks {
        all().forEach { task ->
            task.plugins{
                create("java") {
                    option("lite")
                }
            }
        }
    }
}
```

_user_prefs.proto_
```proto
syntax = "proto3";

option java_package = "ca.uqac.prof.myprotodatastoreapplication";
option java_multiple_files = true;

message UserPreferences {
    bool is_dark_mode = 1;
    int32 font_size = 2;
}
```

_UserPreferencesSerializer.kt_
```kotlin
object UserPreferencesSerializer : Serializer<UserPreferences> {
    override val defaultValue: UserPreferences = UserPreferences.getDefaultInstance()

    @Throws(CorruptionException::class)
    override suspend fun readFrom(input: InputStream): UserPreferences {
        try {
            return UserPreferences.parseFrom(input)
        } catch (e: InvalidProtocolBufferException) {
            throw CorruptionException("Cannot read proto.", e)
        }
    }

    override suspend fun writeTo(t: UserPreferences, output: OutputStream) = t.writeTo(output)
}
```

_MainActivity.kt_
```kotlin
private val Context.userPreferencesDataStore: DataStore<UserPreferences> by dataStore(
    fileName = "user_prefs.pb",
    serializer = UserPreferencesSerializer,
    corruptionHandler = ReplaceFileCorruptionHandler {
        UserPreferences.getDefaultInstance()
    }
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val dataStore = userPreferencesDataStore

        setContent {
            var isDarkMode by remember { mutableStateOf(false) }
            var fontSize by remember { mutableStateOf(14) }

            // Read from DataStore
            LaunchedEffect(Unit) {
                dataStore.data.collect { preferences ->
                    isDarkMode = preferences.isDarkMode
                    fontSize = preferences.fontSize
                }
            }

            Column(modifier = Modifier.padding(16.dp)) {
                Text("Dark Mode: $isDarkMode")
                Text("Font Size: $fontSize")

                Button(onClick = {
                    lifecycleScope.launch {
                        // Toggle Dark Mode and update DataStore
                        dataStore.updateData { preferences ->
                            preferences.toBuilder()
                                .setIsDarkMode(!isDarkMode)
                                .build()
                        }
                    }
                }) {
                    Text("Toggle Dark Mode")
                }

                Button(onClick = {
                    lifecycleScope.launch {
                        // Increment Font Size and update DataStore
                        dataStore.updateData { preferences ->
                            preferences.toBuilder()
                                .setFontSize(fontSize + 1)
                                .build()
                        }
                    }
                }) {
                    Text("Increase Font Size")
                }
            }
        }
    }
}
```

### Explication
TODO

### Documentation
TODO