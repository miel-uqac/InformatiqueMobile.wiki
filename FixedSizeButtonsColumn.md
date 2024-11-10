### Mots clés
TODO

### Exemple
_MainActivity.kt_
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MyButtonFixedSizeTwoColumnsApplicationTheme {
                TwoColumnsMenu()
            }
        }
    }
}

@Composable
fun TwoColumnsMenu() {
    Box(
        modifier = Modifier.fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        LazyVerticalGrid(
            columns = GridCells.Fixed(2),
            horizontalArrangement = Arrangement.spacedBy(16.dp),
            verticalArrangement = Arrangement.spacedBy(16.dp),
            modifier = Modifier.widthIn(max = 320.dp)
        ) {
            items(10) { index ->
                Button(
                    onClick = { /* Do something */ },
                    modifier = Modifier
                        .width(140.dp)
                        .height(60.dp)
                ) {
                    Text(text = "Button $index", fontSize = 16.sp)
                }
            }
        }
    }
}

@Preview(showBackground = true, device = "spec:width=673dp,height=841dp")
@Composable
fun FoldablePreview() {
    MyButtonFixedSizeTwoColumnsApplicationTheme {
        TwoColumnsMenu()
    }
}

@Preview(showBackground = true, device = "spec:width=411dp,height=891dp")
@Composable
fun PhonePreview() {
    MyButtonFixedSizeTwoColumnsApplicationTheme {
        TwoColumnsMenu()
    }
}
```

### Explication
TODO

### Documentation
TODO