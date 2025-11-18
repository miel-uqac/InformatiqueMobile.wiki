### Exemple
_build.gradle.kts (Project)_
```kotlin
id("com.google.devtools.ksp") version "2.0.21-1.0.27" apply false
```

_build.gradle.kts (Module)_
```kotlin
plugins {
  ..
  id("com.google.devtools.ksp")
}

..

dependencies {
  ..
  implementation("androidx.room:room-runtime:2.8.3")
  ksp("androidx.room:room-compiler:2.8.3")
}
```

_MainActivity.kt_
```kotlin
@Entity
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Int = 0,
    val text: String
)

@Dao
interface NoteDao {
    @Insert
    suspend fun insert(note: Note)
    @Query("SELECT * FROM Note")
    fun getAllFlow(): Flow<List<Note>>
}

@Database(entities = [Note::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val db = Room.databaseBuilder(
            applicationContext,
            AppDatabase::class.java,
            "notes_db"
        ).build()
        val dao = db.noteDao()
        enableEdgeToEdge()
        setContent {
            NotesApp(dao)
        }
    }
}

@Composable
fun NotesApp(dao: NoteDao) {
    var text by remember { mutableStateOf("") }

    val notes by dao.getAllFlow().collectAsState(initial = emptyList())
    val scope = rememberCoroutineScope()

    Column(modifier = Modifier.statusBarsPadding().padding(16.dp)) {
        OutlinedTextField(
            value = text,
            onValueChange = { text = it },
            label = { Text("Enter note") },
            modifier = Modifier.fillMaxWidth()
        )
        Button(onClick = {
            val noteText = text
            if (noteText.isNotBlank()) {
                text = "" // clear input immediately
                scope.launch(Dispatchers.IO) {
                    dao.insert(Note(text = noteText))
                }
            }
        }) { Text("Add Note") }
        notes.forEach { note ->
            Text("- ${note.text}")
        }
    }
}
```

### Explication
À venir.

### Documentation
À venir.