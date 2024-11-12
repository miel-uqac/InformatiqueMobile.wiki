### Mots clés
TODO

### Exemple
_build.gradle.kts (Module)_
```kotlin
dependencies {
    // ...

    implementation("androidx.datastore:datastore-preferences:1.1.1")
    implementation("androidx.work:work-runtime-ktx:2.8.1")
}
```

_MainActivity.kt_
```kotlin
val Context.dataStore by preferencesDataStore(name = "sync_prefs")

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        schedulePeriodicSync()
        setContent {
            SyncCounterApp()
        }
    }

    private fun schedulePeriodicSync() {
        val workManager = WorkManager.getInstance(applicationContext)
        val periodicWorkRequest = PeriodicWorkRequestBuilder<SyncWorker>(15, TimeUnit.MINUTES).build()

        workManager.enqueueUniquePeriodicWork(
            "periodic_sync",
            ExistingPeriodicWorkPolicy.KEEP,
            periodicWorkRequest
        )
    }
}

@Composable
fun SyncCounterApp() {
    val context = LocalContext.current
    val syncCountFlow = remember { getSyncCountFlow(context) }
    val syncCount by syncCountFlow.collectAsState(initial = 0)

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        verticalArrangement = Arrangement.Center
    ) {
        Text(text = "Sync Task Counter: $syncCount", style = MaterialTheme.typography.titleMedium)
        Spacer(modifier = Modifier.height(20.dp))
        Text(text = "The background sync task runs every 15 minutes.")
    }
}

fun getSyncCountFlow(context: Context): Flow<Int> {
    val syncCounterKey = intPreferencesKey("sync_count")
    return context.dataStore.data.map { preferences ->
        preferences[syncCounterKey] ?: 0
    }
}

class SyncWorker(appContext: Context, workerParams: WorkerParameters) :
    CoroutineWorker(appContext, workerParams) {

    override suspend fun doWork(): Result {
        Log.d("SyncWorker", "Syncing data...")
        incrementSyncCount(applicationContext)
        return Result.success()
    }

    private suspend fun incrementSyncCount(context: Context) {
        val syncCounterKey = intPreferencesKey("sync_count")
        context.dataStore.edit { preferences ->
            val currentCount = preferences[syncCounterKey] ?: 0
            preferences[syncCounterKey] = currentCount + 1
        }
    }
}
```

### Explication
TODO

### Documentation
TODO