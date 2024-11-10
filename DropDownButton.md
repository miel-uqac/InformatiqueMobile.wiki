### Mots clés
TODO

### Exemple
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyButtonDropDownMenuApplicationTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    MainScreen()
                }
            }
        }
    }
}

@Composable
fun MainScreen() {
    var selectedItem by remember { mutableStateOf("Select an item") }

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        DropDownMenuButton(onItemSelected = { selectedItem = it })
        SelectedItemText(selectedItem = selectedItem)
    }
}

@Composable
fun DropDownMenuButton(onItemSelected: (String) -> Unit) {
    var expanded by remember { mutableStateOf(false) }
    val items = listOf("Item 1", "Item 2", "Item 3")

    Box {
        Button(onClick = { expanded = true }) {
            Text(text = "Show Dropdown Menu")
        }
        DropdownMenu(
            expanded = expanded,
            onDismissRequest = { expanded = false }
        ) {
            items.forEach { item ->
                DropdownMenuItem(
                    text = { Text(item) },
                    onClick = {
                        onItemSelected(item)
                        expanded = false
                    }
                )
            }
        }
    }
}

@Composable
fun SelectedItemText(selectedItem: String) {
    Text(
        text = "Selected: $selectedItem",
        modifier = Modifier.padding(top = 16.dp)
    )
}
```

### Explication
TODO

### Documentation
TODO