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
Ce code illustre l’utilisation de **Room** pour stocker et afficher des notes. L’entité (_entity_) `Note` représente une ligne dans la base de données, et l’interface `NoteDao` définit les opérations possibles, notamment l’insertion et la récupération des notes. La récupération est faite via un `Flow`, ce qui permet à l’interface Compose de réagir automatiquement aux changements dans la base de données. La base de données est créée une seule fois dans `MainActivity` grâce à `Room.databaseBuilder`, puis le DAO est transmis à la fonction `NotesApp`. Dans l’interface, l’utilisateur peut saisir un texte, l’insérer dans la base, et la liste des notes se met immédiatement à jour grâce à la collecte du `Flow` fourni par Room.

### Documentation
* https://developer.android.com/training/data-storage/room
* https://developer.android.com/kotlin/flow