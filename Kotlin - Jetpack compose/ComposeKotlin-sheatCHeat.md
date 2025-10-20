# Kotlin and Jetpack Compose Cheat Sheet


## 1. Variables & Loops

### Syntax Overview
- **Variables**: 
  - `val` for immutable (like `const` in TypeScript): `val name: String = "Alice"`
  - `var` for mutable (like `let`): `var count = 0`
  - Type inference: Types are optional if the compiler can infer them.
- **Loops**:
  - `for`: `for (item in list) { ... }` or `for (i in 1..10) { ... }`
  - `while`: `while (count < 5) { count++ }`
  - Ranges: `1..10`, `10 downTo 1`, `1 until 10` (excludes 10).
  - Step: `for (i in 1..10 step 2) { ... }`

### From Sample Code
In the transaction tracking app, mutable state variables are used for UI reactivity, similar to React’s `useState`:
```kotlin
var amount by rememberSaveable { mutableStateOf(0.0) }  // Mutable double for transaction amount
var transactions by rememberSaveable { mutableStateOf(listOf<Transaction>()) }  // Mutable list
```
Loop to display transactions, akin to mapping in React:
```kotlin
Column {
    for (transaction in transactions) {
        Text("${transaction.description}: $${transaction.amount}")
    }
}
```

### Tips
- Use `val` by default, like `const` in TypeScript, to reduce unintended state changes.
- In Compose, `by mutableStateOf` is like React’s `useState` for reactive UI updates.
- Loops in Compose are less common; prefer `LazyColumn` for lists (like React’s `map`).

## 2. Functions and Lambdas

### Syntax Overview
- **Functions**: 
  - `fun add(a: Int, b: Int): Int { return a + b }`
  - Single-expression: `fun add(a: Int, b: Int) = a + b`
- **Lambdas**: 
  - Syntax: `{ x, y -> x + y }` or `{ it * 2 }` (single param).
  - Used in higher-order functions: `list.map { it + 1 }`
- **Composables**: Functions with `@Composable` build UI, like React components.

### From Sample Code
Composable for adding a transaction, similar to your React `AddTransactionForm`:
```kotlin
@Composable
fun AddTransactionSection(modifier: Modifier = Modifier) {
    var description by rememberSaveable { mutableStateOf("") }
    Button(
        onClick = { 
            if (description.isNotBlank()) {
                transactions = transactions + Transaction(description, amount)
            }
        },  // Lambda for button, like React’s onClick
        enabled = description.isNotBlank()
    ) {
        Text("Add Transaction")
    }
}
```

### Tips
- Think of `@Composable` functions as React functional components.
- Lambdas in `onClick` are like event handlers in React; keep them concise.
- Use default parameters (`modifier = Modifier`) for flexibility, like React props defaults.

## 3. Null-Safety

### Syntax Overview
- Kotlin’s null-safety prevents null pointer errors, similar to TypeScript’s strict null checks.
  - Nullable: `String?` (can be null).
  - Safe call: `nullable?.length` (returns null if `nullable` is null).
  - Elvis operator: `val len = nullable?.length ?: 0` (default if null).
  - `let`: `nullable?.let { doSomething(it) }` (execute if not null).

### From Sample Code
Handling nullable vendor names in transactions, inspired by your TypeScript error handling:
```kotlin
var vendorName by rememberSaveable { mutableStateOf<String?>(null) }
```
```kotlin
Button(
    onClick = { vendorName = description.takeIf { it.isNotBlank() } }
) {
    Text("Set Vendor")
}
if (vendorName != null) {
    Text("Vendor: $vendorName")  // Safe access after null check
}
```

### Tips
- Use `?` for nullable types, like TypeScript’s `string | null`.
- Prefer `takeIf` or `let` over `!!` to avoid errors, aligning with your focus on type safety.
- Check for null explicitly in UI, similar to conditional rendering in React.

## 4. Data Classes & Copy

### Syntax Overview
- **Data Class**: 
  - `data class Transaction(val description: String, val amount: Double)`
  - Auto-generates `equals()`, `hashCode()`, `toString()`, `copy()`.
- **Copy**: `val updated = transaction.copy(amount = 100.0)` (immutable copy).

### From Sample Code
Data class for transactions, mirroring your structured data approach in React:
```kotlin
data class Transaction(val description: String, val amount: Double, val id: Int = 0)
```
Usage in state:
```kotlin
var transactions by rememberSaveable { mutableStateOf(listOf<Transaction>()) }
// Add: transactions = transactions + Transaction("Coffee", 5.0)
// Update: transactions = transactions.map { if (it.id == 1) it.copy(amount = 10.0) else it }
```

### Tips
- Use data classes for structured data, like TypeScript interfaces in your React projects.
- `copy()` is ideal for immutable updates, similar to spreading objects in React (`{ ...state, key: value }`).
- Add an `id` field for unique identification, as you did in your transaction tracker.

## 5. Collections

### Syntax Overview
- **Lists**: `listOf(1, 2, 3)` (immutable), `mutableListOf<Int>()` (mutable).
- **Maps**: `mapOf("id" to 1, "name" to "Alice")`.
- **Sets**: `setOf(1, 2, 3)` (no duplicates).
- Operations: `filter`, `map`, `forEach`, e.g., `list.filter { it > 0 }.map { it * 2 }`.

### From Sample Code
Managing transactions as a list, similar to your React state arrays:
```kotlin
var transactions by rememberSaveable { mutableStateOf(listOf<Transaction>()) }
// Add transaction
Button(onClick = { transactions = transactions + Transaction("Lunch", 12.0) }) {
    Text("Add")
}
// Display
LazyColumn {
    items(transactions) { transaction ->
        Text("${transaction.description}: $${transaction.amount}")
    }
}
```

### Tips
- Use `LazyColumn` for lists in Compose, like React’s `map` for rendering lists.
- Prefer immutable `listOf` unless updates are needed, aligning with your React immutability practices.
- Chain `filter` and `map` for data processing, similar to PHP’s `array_filter` and `array_map`.

## Additional Tips for Your Apps
- **Compose & React**: Compose’s declarative UI is like React; think of `Column` as `<div>` with flexbox.
- **Modularity**: Structure composables like your React components, keeping them small and reusable.
- **Error Handling**: Use Kotlin’s null-safety and try-catch, like your TypeScript null checks and PHP error handling.
- **Android Studio**: Enable `@Preview` for quick UI testing, similar to React’s Storybook.
- **Next Steps**: Add navigation (like React Router) or integrate with a backend API, as you did with PHP.

## Full Sample Code Reference
Below is the updated sample code for a transaction tracking app, organized by file, tailored to your style.

### MainActivity.kt (package com.solicode.transactions)
```kotlin
package com.solicode.transactions

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.runtime.Composable
import androidx.compose.ui.tooling.preview.Preview
import com.solicode.transactions.ui.MainScreen
import com.solicode.transactions.ui.theme.TransactionsTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent { TransactionsTheme { MainScreen() } }
    }
}

@Composable
fun App() {
    TransactionsTheme {
        MainScreen()
    }
}

@Preview(showBackground = true)
@Composable
fun PreviewApp() {
    App()
}
```

### MainScreen.kt (package com.solicode.transactions.ui)
```kotlin
package com.solicode.transactions.ui

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.verticalScroll
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun MainScreen(modifier: Modifier = Modifier) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(16.dp)
            .verticalScroll(rememberScrollState()),
        verticalArrangement = Arrangement.spacedBy(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        AddTransactionSection()
        TransactionListSection()
    }
}
```

### AddTransactionSection.kt (package com.solicode.transactions.ui)
```kotlin
package com.solicode.transactions.ui

import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.material3.Button
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier

@Composable
fun AddTransactionSection(modifier: Modifier = Modifier) {
    var description by rememberSaveable { mutableStateOf("") }
    var amount by rememberSaveable { mutableStateOf("") }
    var transactions by rememberSaveable { mutableStateOf(listOf<Transaction>()) }

    Column(modifier = modifier.fillMaxWidth()) {
        OutlinedTextField(
            value = description,
            onValueChange = { description = it },
            label = { Text("Description") },
            placeholder = { Text("e.g., Coffee") }
        )
        OutlinedTextField(
            value = amount,
            onValueChange = { amount = it },
            label = { Text("Amount") },
            placeholder = { Text("e.g., 5.0") }
        )
        Button(
            onClick = {
                val amt = amount.toDoubleOrNull()
                if (description.isNotBlank() && amt != null) {
                    transactions = transactions + Transaction(description, amt, transactions.size + 1)
                    description = ""
                    amount = ""
                }
            },
            enabled = description.isNotBlank() && amount.toDoubleOrNull() != null
        ) {
            Text("Add Transaction")
        }
    }
}
```

### TransactionListSection.kt (package com.solicode.transactions.ui)
```kotlin
package com.solicode.transactions.ui

import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier

data class Transaction(val description: String, val amount: Double, val id: Int = 0)

@Composable
fun TransactionListSection(modifier: Modifier = Modifier) {
    var transactions by rememberSaveable { mutableStateOf(listOf<Transaction>()) }
    LazyColumn(modifier = modifier) {
        items(transactions) { transaction ->
            Text("${transaction.description}: $${transaction.amount} (ID: ${transaction.id})")
        }
    }
}
```