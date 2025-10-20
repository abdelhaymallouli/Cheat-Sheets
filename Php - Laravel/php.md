
# PHP Cheat Sheet

## 1. Basics

### Syntax Overview
```php
<?php
echo "Transaction System";  // Output (like console.log in React)
print "Welcome";           // Alternative output (less common)
?>
// Comments
// Single-line (like // in TypeScript)
// # Another single-line
/* Multi-line (like /* */ in TypeScript) */
```

### From Sample Code
For your transaction app:
```php
<?php
echo "Transaction Tracker v1.0";
?>
```

### Tips
- Use `echo` for simple outputs, like rendering text in React components.
- Keep PHP files clean with `<?php` at the start, similar to structured TypeScript files.
- Avoid `print` unless needed, as it’s slightly slower.

## 2. Variables & Data Types

### Syntax Overview
```php
$transaction = "Coffee Purchase";  // String
$amount = 5.99;                   // Float
$count = 10;                      // Integer
$is_paid = true;                  // Boolean
$items = ["Coffee", "Lunch"];     // Indexed array
$details = ["id" => 1, "user" => "John"]; // Associative array
$empty = null;                    // Null

// Type casting
$amount_int = (int) "5";          // String to int
$amount_str = (string) 5.99;      // Float to string
```

### From Sample Code
For transaction tracking:
```php
$transaction = ["description" => "Coffee", "amount" => 5.99];
$transaction_id = (int) $_GET['id'] ?? 0;  // Safe cast from URL param
```

### Tips
- Variables are like `let` in TypeScript; no strict types, but casting helps.
- Use descriptive names (e.g., `$transaction_amount`) like your React state variables.
- Check types with `is_string()`, `is_float()`, etc., for safety, like TypeScript type guards.

## 3. Constants

### Syntax Overview
```php
define("APP_NAME", "Transaction Tracker");
const TAX_RATE = 0.08;
echo APP_NAME;  // Transaction Tracker
echo TAX_RATE;  // 0.08
```

### From Sample Code
In your app:
```php
define("CURRENCY", "USD");
echo "Total in " . CURRENCY . ": $amount";
```

### Tips
- Use `const` for fixed values, like `const` in TypeScript.
- Define constants in a config file, similar to your React constants or `.env`.
- Avoid changing constants; they’re immutable like React’s `useState` initial values.

## 4. Strings

### Syntax Overview
```php
$desc = "Coffee Purchase";
strlen($desc);                    // Length: 14
strtoupper($desc);                // COFFEE PURCHASE
strtolower($desc);                // coffee purchase
substr($desc, 0, 6);              // Coffee
strpos($desc, "Purchase");        // 7
str_replace("Coffee", "Tea", $desc); // Tea Purchase
trim("  Coffee  ");               // Coffee
explode(" ", $desc);              // ["Coffee", "Purchase"]
implode("-", ["Coffee", "Purchase"]); // Coffee-Purchase
```

### From Sample Code
Formatting transaction descriptions:
```php
$desc = "Coffee Purchase";
$short_desc = substr($desc, 0, 10); // Coffee Pur
$keywords = explode(" ", $desc);    // ["Coffee", "Purchase"]
```

### Tips
- String functions are like JavaScript’s `slice`, `split`, etc., in React.
- Use `htmlspecialchars()` for safe output, like sanitizing in React to prevent XSS.
- Combine strings with `.` (concatenation), similar to template literals.

## 5. Numbers

### Syntax Overview
```php
abs(-10.5);          // 10.5
round(3.567, 2);     // 3.57
ceil(3.2);           // 4
floor(3.8);          // 3
rand(1, 100);        // Random number
number_format(12345.678, 2); // 12,345.68
```

### From Sample Code
Calculating transaction totals:
```php
$amount = 15.678;
$formatted = number_format($amount, 2); // 15.68
$total = round($amount + ($amount * TAX_RATE), 2);
```

### Tips
- Use `number_format` for user-friendly displays, like formatting prices in React.
- Round numbers for financial calculations, similar to your transaction math in TypeScript.
- Avoid floating-point precision issues with `round()` or `bcmath` functions.

## 6. Arrays

### Syntax Overview
```php
$transactions = ["Coffee", "Lunch"];
$details = ["id" => 1, "amount" => 5.99];

// Access
echo $transactions[0]; // Coffee
echo $details["amount"]; // 5.99

// Array functions
count($transactions);              // 2
array_push($transactions, "Dinner"); // Add
array_pop($transactions);          // Remove last
array_shift($transactions);        // Remove first
array_unshift($transactions, "Breakfast"); // Add first
in_array("Coffee", $transactions); // true
array_keys($details);              // ["id", "amount"]
array_values($details);            // [1, 5.99]
array_merge($transactions, ["Snack"]); // Add array
sort($transactions);               // Sort ascending
rsort($transactions);              // Sort descending
```

### From Sample Code
Managing transactions:
```php
$transactions = [
    ["id" => 1, "desc" => "Coffee", "amount" => 5.99],
    ["id" => 2, "desc" => "Lunch", "amount" => 12.50]
];
array_push($transactions, ["id" => 3, "desc" => "Dinner", "amount" => 20.00]);
```

### Tips
- Arrays are like JavaScript arrays/objects in React state.
- Use `array_filter` and `array_map` like JavaScript’s `filter` and `map` for data processing.
- Keep arrays structured, like your TypeScript interfaces for transactions.

## 7. Operators

### Syntax Overview
```php
// Arithmetic
$total = $amount + $tax; // +, -, *, /, %, ** (exponent)

// Assignment
$amount += 10; // =, +=, -=, *=, /=, %=

// Comparison
$valid = $amount == 5.99; // ==, ===, !=, !==, <, >, <=, >=

// Logical
$allowed = $amount > 0 && $is_paid; // &&, ||, !

// Increment/Decrement
$count++; // ++, --
```

### From Sample Code
Checking transaction validity:
```php
$amount = 5.99;
$is_valid = $amount > 0 && isset($details["desc"]);
```

### Tips
- Use `===` for strict comparison, like TypeScript’s strict equality.
- Combine logical operators for validation, similar to React form checks.
- Be cautious with `++` in loops, like in your PHP CLI scripts.

## 8. Conditional Statements

### Syntax Overview
```php
$amount = 15.00;
if ($amount > 10) {
    echo "High value";
} elseif ($amount > 5) {
    echo "Medium value";
} else {
    echo "Low value";
}

// Ternary
$status = $amount > 0 ? "Pending" : "Empty";

// Null coalescing
$desc = $_POST['desc'] ?? "No description";
```

### From Sample Code
Validating transactions:
```php
$amount = $_POST['amount'] ?? 0;
$status = $amount > 0 ? "Valid" : "Invalid";
```

### Tips
- Ternary operators are like JavaScript’s ternary in React.
- Use null coalescing (`??`) for safe input handling, like TypeScript’s optional chaining.
- Keep conditions simple, moving complex logic to functions, like your React components.

## 9. Loops

### Syntax Overview
```php
// For
for ($i = 0; $i < 3; $i++) {
    echo $i;
}

// While
$count = 0;
while ($count < 3) {
    echo $count;
    $count++;
}

// Foreach
$transactions = ["Coffee", "Lunch"];
foreach ($transactions as $item) {
    echo $item;
}

// Foreach with key
$details = ["id" => 1, "amount" => 5.99];
foreach ($details as $key => $value) {
    echo "$key: $value";
}
```

### From Sample Code
Displaying transactions:
```php
$transactions = [
    ["desc" => "Coffee", "amount" => 5.99],
    ["desc" => "Lunch", "amount" => 12.50]
];
foreach ($transactions as $t) {
    echo "{$t['desc']}: {$t['amount']}<br>";
}
```

### Tips
- `foreach` is like `map` in React for rendering lists.
- Use `break` or `continue` for control, like in your PHP CLI loops.
- Avoid nested loops for performance, similar to optimizing React renders.

## 10. Functions

### Syntax Overview
```php
function calculate_total(float $amount, float $tax_rate = 0.08): float {
    return $amount + ($amount * $tax_rate);
}

// Anonymous function
$format_amount = function($amount) {
    return number_format($amount, 2);
};

// Arrow function (PHP 7.4+)
$double = fn($x) => $x * 2;

// Variadic
function sum(...$numbers): float {
    return array_sum($numbers);
}
```

### From Sample Code
Transaction helper:
```php
function format_transaction(array $t): string {
    return "{$t['desc']}: $" . number_format($t['amount'], 2);
}
echo format_transaction(["desc" => "Coffee", "amount" => 5.99]);
```

### Tips
- Functions are like React functional components or TypeScript utilities.
- Use type hints (`float`, `array`) for safety, like TypeScript types.
- Keep functions single-purpose, as you do in your modular React code.

## 11. Superglobals

### Syntax Overview
```php
$_GET['id'];      // URL params (e.g., ?id=1)
$_POST['desc'];   // Form data
$_SESSION['user']; // Session data
$_COOKIE['theme']; // Cookies
$_FILES['receipt']; // File uploads
$_SERVER['REQUEST_URI']; // Server info
```

### From Sample Code
Handling form input:
```php
$desc = $_POST['desc'] ?? "Unknown";
$amount = $_POST['amount'] ?? 0;
```

### Tips
- Superglobals are like React’s `useParams` or `formData` for accessing data.
- Always sanitize inputs with `htmlspecialchars()`, like React’s XSS prevention.
- Use `$_SESSION` for user state, similar to your PHP session management.

## 12. Forms & Input

### Syntax Overview
```html
<form method="post" action="process.php">
    <input type="text" name="desc">
    <input type="number" name="amount" step="0.01">
    <button type="submit">Add</button>
</form>
<?php
$desc = htmlspecialchars($_POST['desc'] ?? '');
$amount = (float) ($_POST['amount'] ?? 0);
?>
```

### From Sample Code
Transaction form:
```html
<form method="post" action="save_transaction.php">
    <input type="text" name="desc" required>
    <input type="number" name="amount" step="0.01" required>
    <button>Add Transaction</button>
</form>
```

### Tips
- Validate and sanitize inputs, like your React form validation.
- Use `required` in HTML for basic checks, like React form constraints.
- Process forms in separate files for modularity, like your PHP scripts.

## 13. File Handling

### Syntax Overview
```php
$content = file_get_contents("transactions.txt"); // Read
file_put_contents("transactions.txt", "Coffee:5.99\n", FILE_APPEND); // Append
unlink("transactions.txt"); // Delete
```

### From Sample Code
Saving transactions:
```php
$transaction = "Coffee:5.99\n";
file_put_contents("data/transactions.txt", $transaction, FILE_APPEND);
```

### Tips
- Use file handling for simple storage, like your PHP CLI data files.
- Prefer databases (e.g., MySQL) for complex apps, like your Laravel setup.
- Check file existence with `file_exists()` to avoid errors.

## 14. Sessions & Cookies

### Syntax Overview
```php
session_start();
$_SESSION['user_id'] = 1;

setcookie("theme", "dark", time() + 3600); // 1 hour
```

### From Sample Code
User session for transactions:
```php
session_start();
$_SESSION['transaction_count'] = ($_SESSION['transaction_count'] ?? 0) + 1;
```

### Tips
- Sessions are like React’s `useContext` for persistent user data.
- Cookies are like local storage in React; use for non-sensitive data.
- Always call `session_start()` at the top, like your PHP session scripts.

## 15. Classes & OOP

### Syntax Overview
```php
interface TransactionInterface {
    public function getDetails(): string;
}

trait Logger {
    public function log($msg) {
        echo "Log: $msg";
    }
}

class Transaction implements TransactionInterface {
    public $desc;
    protected $amount;
    private $id;
    const TYPE = "Expense";
    static $count = 0;

    use Logger;

    public function __construct(string $desc, float $amount) {
        $this->desc = $desc;
        $this->amount = $amount;
        $this->id = ++self::$count;
    }

    public function getDetails(): string {
        return "{$this->desc}: {$this->amount}";
    }
}

class IncomeTransaction extends Transaction {
    public function getDetails(): string {
        return "Income: {$this->desc} - {$this->amount}";
    }
}

$trans = new Transaction("Coffee", 5.99);
echo $trans->getDetails();
```

### From Sample Code
Transaction class:
```php
$trans = new Transaction("Lunch", 12.50);
$trans->log("Transaction created");
```

### Tips
- Classes are like TypeScript classes or React components with state.
- Use interfaces for type safety, like TypeScript interfaces in your projects.
- Traits are like reusable React hooks or PHP helper classes.

## 16. Error Handling

### Syntax Overview
```php
try {
    if (!isset($_POST['amount'])) {
        throw new Exception("Amount missing");
    }
} catch (Exception $e) {
    echo $e->getMessage();
} finally {
    echo "Processed";
}
```

### From Sample Code
Validating transaction input:
```php
try {
    $amount = (float) $_POST['amount'];
    if ($amount <= 0) throw new Exception("Invalid amount");
} catch (Exception $e) {
    echo "Error: " . $e->getMessage();
}
```

### Tips
- Use `try-catch` like TypeScript’s error handling in async functions.
- Enable error reporting during development, like your PHP CLI debugging.
- Log errors to files for production, similar to your React error boundaries.

## 17. Useful Functions

### Syntax Overview
```php
isset($_POST['desc']);     // Check if set
empty($desc);              // Check if empty
is_array($transactions);   // Check type
var_dump($trans);          // Debug info
json_encode($transactions); // To JSON
header("Location: index.php"); // Redirect
```

### From Sample Code
Debugging transactions:
```php
var_dump($transactions);
echo json_encode($transactions);
```

### Tips
- `var_dump` and `print_r` are like `console.log` for debugging.
- Use `json_encode` for API responses, like your React fetch responses.
- Redirect with `header()` for navigation, like React’s `useNavigate`.

## 18. Database (MySQLi)

### Syntax Overview
```php
$conn = new mysqli("localhost", "user", "pass", "transactions");
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT * FROM transactions";
$result = $conn->query($sql);
while ($row = $result->fetch_assoc()) {
    echo $row['desc'] . ": " . $row['amount'];
}
$conn->close();
```

### From Sample Code
Fetching transactions:
```php
$result = $conn->query("SELECT * FROM transactions WHERE user_id = 1");
while ($row = $result->fetch_assoc()) {
    echo "{$row['desc']}: {$row['amount']}<br>";
}
```

### Tips
- MySQLi is like your raw PHP database queries; consider PDO for flexibility.
- Sanitize inputs with prepared statements, like your Laravel queries.
- Close connections to avoid leaks, similar to cleanup in React effects.

## 19. Namespaces

### Syntax Overview
```php
namespace App\Models;

class Transaction {
    public function save() {
        return "Saved";
    }
}

use App\Models\Transaction;
$trans = new Transaction();
echo $trans->save();
```

### From Sample Code
Organizing transaction logic:
```php
namespace App\Models;
class Transaction {
    public $desc;
    public function __construct($desc) {
        $this->desc = $desc;
    }
}
```

### Tips
- Namespaces are like TypeScript modules or React folder structures.
- Use `use` statements to import, similar to `import` in React.
- Organize classes in `App\` like your Laravel `app/` structure.

## Full Sample Code Reference
Below is a sample PHP script for your transaction tracking app.

### index.php
```php
<?php
session_start();
define("CURRENCY", "USD");

$transactions = $_SESSION['transactions'] ?? [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    try {
        $desc = htmlspecialchars($_POST['desc'] ?? '');
        $amount = (float) ($_POST['amount'] ?? 0);
        if (empty($desc) || $amount <= 0) {
            throw new Exception("Invalid input");
        }
        $transactions[] = ["desc" => $desc, "amount" => $amount];
        $_SESSION['transactions'] = $transactions;
        header("Location: index.php");
        exit;
    } catch (Exception $e) {
        $error = $e->getMessage();
    }
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Transaction Tracker</title>
</head>
<body>
    <h1>Transaction Tracker</h1>
    <?php if (isset($error)): ?>
        <p style="color: red;"><?php echo $error; ?></p>
    <?php endif; ?>
    <form method="post">
        <input type="text" name="desc" placeholder="Description" required>
        <input type="number" name="amount" step="0.01" placeholder="Amount" required>
        <button type="submit">Add Transaction</button>
    </form>
    <h2>Transactions</h2>
    <?php if (count($transactions) > 0): ?>
        <ul>
            <?php foreach ($transactions as $t): ?>
                <li><?php echo "{$t['desc']}: " . CURRENCY . " " . number_format($t['amount'], 2); ?></li>
            <?php endforeach; ?>
        </ul>
    <?php else: ?>
        <p>No transactions yet.</p>
    <?php endif; ?>
</body>
</html>
```

## Additional Tips for Your PHP Journey
- **React to PHP**: PHP’s `echo` and Blade-like templates are similar to React’s JSX; arrays are like state objects.
- **Modularity**: Structure functions and classes like your React components or TypeScript utilities.
- **Error Handling**: Use `try-catch` and validation like your TypeScript checks or Laravel validation.
- **Next Steps**: Integrate with MySQL for persistent storage, like your Laravel migrations, or use a framework like Laravel for scalability.
- **Resources**: Check PHP.net or explore Laravel for structured PHP development, similar to React’s ecosystem.

