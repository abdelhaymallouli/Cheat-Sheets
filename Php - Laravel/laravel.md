# Laravel Cheat Sheet 

## 1. Installation

### Syntax Overview
- Install Laravel via Composer:
  ```bash
  composer create-project laravel/laravel transaction-app
  cd transaction-app
  php artisan serve  # Starts server at http://localhost:8000
  ```
- Initial setup:
  ```bash
  cp .env.example .env  # Copy environment file
  php artisan key:generate  # Generate app key
  ```
- Configure database in `.env`:
  ```env
  DB_CONNECTION=mysql
  DB_HOST=127.0.0.1
  DB_PORT=3306
  DB_DATABASE=transactions
  DB_USERNAME=root
  DB_PASSWORD=
  ```
- Run migrations:
  ```bash
  php artisan migrate
  ```

### From Sample Code
The sample code assumes a transaction tracking app with a MySQL database named `transactions`. After setting up `.env`, run:
```bash
php artisan migrate  # Creates tables for transactions and users
```

### Tips
- Like your PHP CLI scripts, use `php artisan` for repetitive tasks.
- Keep `.env` secure (don’t commit to Git), similar to environment variables in React.
- Test the server with `php artisan serve` to ensure setup is correct.

## 2. Directory Structure

### Syntax Overview
- Key folders:
  - `app/` → Models, Controllers, Services (like your React components or PHP classes).
  - `routes/` → Define routes (`web.php` for web, `api.php` for APIs).
  - `database/` → Migrations, seeders (like database scripts in PHP).
  - `resources/views/` → Blade templates (like React JSX).
  - `public/` → Assets (CSS, JS, like `public/` in React).
  - `config/` → App settings (like `.env` or TypeScript configs).

### From Sample Code
For your transaction app:
- `app/Models/Transaction.php` → Defines the `Transaction` model.
- `routes/web.php` → Routes for transaction CRUD.
- `resources/views/transactions/index.blade.php` → Displays transaction list.

### Tips
- Organize controllers and models like your React components for modularity.
- Use `resources/views/partials` for reusable Blade templates, similar to React components.

## 3. Routing

### Syntax Overview
- Define routes in `routes/web.php`:
  ```php
  Route::get('/', fn() => view('welcome'));  // Basic route
  Route::get('/transactions', [TransactionController::class, 'index'])->name('transactions.index');
  ```
- Route types:
  - `Route::post('/store', [Controller::class, 'store'])` → Form submissions.
  - `Route::put('/update/{id}', [Controller::class, 'update'])` → Updates.
  - `Route::delete('/delete/{id}', [Controller::class, 'destroy'])` → Deletes.
- Named routes: `->name('route.name')` for easy reference.
- Middleware: `->middleware('auth')` for protected routes.
- Route groups:
  ```php
  Route::middleware(['auth'])->group(function () {
      Route::get('/dashboard', [DashboardController::class, 'index']);
  });
  ```

### From Sample Code
For your transaction app:
```php
use App\Http\Controllers\TransactionController;

Route::get('/transactions', [TransactionController::class, 'index'])->name('transactions.index');
Route::post('/transactions', [TransactionController::class, 'store'])->name('transactions.store');
```

### Tips
- Named routes (`route('transactions.index')`) are like React Router’s `Link` for navigation.
- Use route groups for authenticated routes, similar to protecting routes in React.
- Test routes with `php artisan route:list`, like debugging React Router.

## 4. Controllers

### Syntax Overview
- Create a controller:
  ```bash
  php artisan make:controller TransactionController
  ```
- Example controller:
  ```php
  namespace App\Http\Controllers;

  use App\Models\Transaction;
  use Illuminate\Http\Request;

  class TransactionController extends Controller {
      public function index() {
          $transactions = Transaction::all();
          return view('transactions.index', compact('transactions'));
      }

      public function store(Request $request) {
          $data = $request->validate([
              'description' => 'required|string|max:255',
              'amount' => 'required|numeric|min:0',
          ]);
          Transaction::create($data);
          return redirect()->route('transactions.index')->with('success', 'Transaction added!');
      }
  }
  ```

### From Sample Code
The `TransactionController` handles listing and adding transactions, similar to your React `TransactionList` and `AddTransactionForm`:
```php
public function index() {
    return view('transactions.index', ['transactions' => Transaction::all()]);
}
```

### Tips
- Keep controllers thin, like React components; move logic to models or services.
- Use `validate()` for form data, similar to TypeScript type checks.
- Return `redirect()->route()` for navigation, like React’s `useNavigate`.

## 5. Models

### Syntax Overview
- Create a model with migration:
  ```bash
  php artisan make:model Transaction -m
  ```
- Example model:
  ```php
  namespace App\Models;

  use Illuminate\Database\Eloquent\Model;

  class Transaction extends Model {
      protected $fillable = ['description', 'amount', 'user_id'];
  }
  ```

### From Sample Code
`Transaction` model for your app:
```php
class Transaction extends Model {
    protected $fillable = ['description', 'amount', 'user_id'];

    public function user() {
        return $this->belongsTo(User::class);
    }
}
```

### Tips
- Use `$fillable` for mass assignment, like TypeScript interfaces for safe props.
- Models are like your PHP classes for database interaction.
- Add relationships (e.g., `belongsTo`) for structured data, like your transaction-user links.

## 6. Migrations

### Syntax Overview
- Create a migration:
  ```bash
  php artisan make:migration create_transactions_table
  ```
- Example migration:
  ```php
  public function up() {
      Schema::create('transactions', function (Blueprint $table) {
          $table->id();
          $table->string('description');
          $table->decimal('amount', 8, 2);
          $table->foreignId('user_id')->constrained()->onDelete('cascade');
          $table->timestamps();
      });
  }
  ```
- Run migrations:
  ```bash
  php artisan migrate
  ```
- Rollback:
  ```bash
  php artisan migrate:rollback
  ```

### From Sample Code
Migration for transactions:
```php
Schema::create('transactions', function (Blueprint $table) {
    $table->id();
    $table->string('description');
    $table->decimal('amount', 8, 2);
    $table->foreignId('user_id')->constrained();
    $table->timestamps();
});
```

### Tips
- Migrations are like database scripts in your PHP projects; keep them version-controlled.
- Use `foreignId` for relationships, similar to linking tables in your PHP apps.
- Test migrations with `php artisan migrate:fresh` to reset and re-run.

## 7. Blade Templates

### Syntax Overview
- Basic Blade template:
  ```blade
  <!-- resources/views/transactions/index.blade.php -->
  <!DOCTYPE html>
  <html>
  <head>
      <title>Transactions</title>
  </head>
  <body>
      <h1>{{ $title }}</h1>
      @if($transactions->count())
          <ul>
              @foreach($transactions as $transaction)
                  <li>{{ $transaction->description }}: ${{ $transaction->amount }}</li>
              @endforeach
          </ul>
      @else
          <p>No transactions found.</p>
      @endif
      @include('partials.footer')
  </body>
  </html>
  ```

### From Sample Code
Transaction list view:
```blade
<h1>Transaction List</h1>
@foreach($transactions as $transaction)
    <div>{{ $transaction->description }}: ${{ $transaction->amount }}</div>
@endforeach
```

### Tips
- Blade’s `@foreach` is like React’s `map` for rendering lists.
- Use `@include` for reusable partials, like React components.
- Keep templates simple, moving logic to controllers or models, as you prefer in React.

## 8. Requests & Validation

### Syntax Overview
- Access request data:
  ```php
  $request->all();  // All inputs
  $request->input('description');  // Single input
  $request->has('amount');  // Check if exists
  ```
- Validate:
  ```php
  $request->validate([
      'description' => 'required|string|max:255',
      'amount' => 'required|numeric|min:0',
  ]);
  ```

### From Sample Code
Validation in `TransactionController`:
```php
public function store(Request $request) {
    $data = $request->validate([
        'description' => 'required|string|max:255',
        'amount' => 'required|numeric|min:0',
    ]);
    Transaction::create($data);
    return redirect()->route('transactions.index');
}
```

### Tips
- Validation rules are like TypeScript type checks for form inputs.
- Use `validate()` to keep controllers clean, similar to your React form validation.
- Store validated data in `$data` for clarity, as you do in PHP.

## 9. Eloquent ORM

### Syntax Overview
- CRUD operations:
  ```php
  // Create
  Transaction::create(['description' => 'Coffee', 'amount' => 5.0, 'user_id' => 1]);
  // Read
  $transactions = Transaction::all();
  $transaction = Transaction::find(1);
  // Update
  $transaction = Transaction::find(1);
  $transaction->amount = 10.0;
  $transaction->save();
  // Delete
  Transaction::find(1)->delete();
  ```
- Relationships:
  ```php
  class Transaction extends Model {
      public function user() {
          return $this->belongsTo(User::class);
      }
  }
  $transaction->user;  // Access related user
  ```

### From Sample Code
Fetching transactions:
```php
$transactions = Transaction::where('user_id', auth()->id())->get();
```

### Tips
- Eloquent is like your PHP database queries but more structured.
- Use `where` and `find` for precise queries, similar to SQL in your PHP apps.
- Chain queries (`where()->get()`) like array methods in TypeScript.

## 10. Middleware

### Syntax Overview
- Create middleware:
  ```bash
  php artisan make:middleware RestrictToOwner
  ```
- Example middleware:
  ```php
  public function handle($request, Closure $next) {
      if ($request->user()->id !== $request->route('id')) {
          return redirect()->route('transactions.index');
      }
      return $next($request);
  }
  ```
- Register in `app/Http/Kernel.php`:
  ```php
  protected $routeMiddleware = [
      'owner' => \App\Http\Middleware\RestrictToOwner::class,
  ];
  ```
- Apply:
  ```php
  Route::get('/transactions/{id}', [TransactionController::class, 'show'])->middleware('owner');
  ```

### From Sample Code
Protect transaction routes:
```php
Route::middleware(['auth', 'owner'])->group(function () {
    Route::get('/transactions/{id}', [TransactionController::class, 'show']);
});
```

### Tips
- Middleware is like React’s route guards or PHP access checks.
- Keep middleware focused, similar to single-responsibility React hooks.
- Test middleware with `php artisan route:list`.

## 11. Authentication (Laravel Breeze)

### Syntax Overview
- Install Breeze:
  ```bash
  composer require laravel/breeze --dev
  php artisan breeze:install
  npm install && npm run dev
  php artisan migrate
  ```
- Routes:
  - `/login` → Login page.
  - `/register` → Registration page.
  - `Route::post('/logout')` → Logout.

### From Sample Code
Protect transaction routes:
```php
Route::middleware('auth')->group(function () {
    Route::get('/transactions', [TransactionController::class, 'index']);
});
```

### Tips
- Breeze is like setting up auth in React with a backend, but simpler.
- Use `auth()->user()` to access the logged-in user, like your PHP session handling.
- Customize Breeze templates in `resources/views/auth/` for your UI needs.

## 12. Artisan Commands

### Syntax Overview
- Common commands:
  ```bash
  php artisan list  # List commands
  php artisan route:list  # List routes
  php artisan make:model Transaction -m  # Model + migration
  php artisan migrate  # Run migrations
  php artisan tinker  # Interactive shell
  php artisan db:seed  # Seed database
  ```

### From Sample Code
Create transaction model:
```bash
php artisan make:model Transaction -m
```

### Tips
- Use `tinker` for quick database tests, like your PHP CLI scripts.
- Automate repetitive tasks with `php artisan`, similar to your CLI tools.
- Check `route:list` to debug routing issues, like React Router debugging.

## 13. File Storage

### Syntax Overview
- Store file:
  ```php
  $request->file('receipt')->store('receipts');
  ```
- Retrieve URL:
  ```php
  Storage::url('receipts/file.jpg');
  ```

### From Sample Code
Store transaction receipt:
```php
public function store(Request $request) {
    $data = $request->validate(['description' => 'required', 'amount' => 'required|numeric']);
    if ($request->hasFile('receipt')) {
        $data['receipt_path'] = $request->file('receipt')->store('receipts');
    }
    Transaction::create($data);
}
```

### Tips
- File storage is like handling uploads in PHP; configure in `config/filesystems.php`.
- Use public disk for assets, similar to React’s `public/` folder.
- Validate file types (`$request->file('receipt')->extension()`).

## 14. Flash Messages

### Syntax Overview
- Set message:
  ```php
  return redirect()->route('transactions.index')->with('success', 'Transaction added!');
  ```
- Display in Blade:
  ```blade
  @if(session('success'))
      <div class="alert alert-success">{{ session('success') }}</div>
  @endif
  ```

### From Sample Code
Show success message:
```blade
@if(session('success'))
    <div>{{ session('success') }}</div>
@endif
```

### Tips
- Flash messages are like React’s toast notifications.
- Style messages with CSS, similar to your React UI feedback.
- Use `with()` for user feedback after actions, like PHP redirects.

## 15. Helpers & Utilities

### Syntax Overview
- Common helpers:
  ```php
  route('transactions.index');  // Named route URL
  url('/transactions');  // Full URL
  asset('css/app.css');  // Asset path
  bcrypt('password');  // Hash password
  now();  // Current timestamp
  ```

### From Sample Code
Redirect with named route:
```php
return redirect()->route('transactions.index');
```

### Tips
- Helpers are like utility functions in your TypeScript/React projects.
- Use `route()` for maintainable URLs, avoiding hardcoding.
- Explore `Illuminate\Support` for more helpers, like PHP’s built-in functions.

## Full Sample Code Reference
Below is the sample code for your transaction tracking app, organized by file.

### routes/web.php
```php
<?php

use App\Http\Controllers\TransactionController;
use Illuminate\Support\Facades\Route;

Route::get('/', fn() => view('welcome'))->name('home');
Route::middleware('auth')->group(function () {
    Route::get('/transactions', [TransactionController::class, 'index'])->name('transactions.index');
    Route::post('/transactions', [TransactionController::class, 'store'])->name('transactions.store');
});
```

### app/Models/Transaction.php
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Transaction extends Model {
    protected $fillable = ['description', 'amount', 'user_id'];

    public function user() {
        return $this->belongsTo(User::class);
    }
}
```

### app/Http/Controllers/TransactionController.php
```php
<?php

namespace App\Http\Controllers;

use App\Models\Transaction;
use Illuminate\Http\Request;

class TransactionController extends Controller {
    public function index() {
        $transactions = Transaction::where('user_id', auth()->id())->get();
        return view('transactions.index', compact('transactions'));
    }

    public function store(Request $request) {
        $data = $request->validate([
            'description' => 'required|string|max:255',
            'amount' => 'required|numeric|min:0',
        ]);
        $data['user_id'] = auth()->id();
        Transaction::create($data);
        return redirect()->route('transactions.index')->with('success', 'Transaction added!');
    }
}
```

### database/migrations/xxxx_create_transactions_table.php
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up() {
        Schema::create('transactions', function (Blueprint $table) {
            $table->id();
            $table->string('description');
            $table->decimal('amount', 8, 2);
            $table->foreignId('user_id')->constrained()->onDelete('cascade');
            $table->timestamps();
        });
    }

    public function down() {
        Schema::dropIfExists('transactions');
    }
};
```

### resources/views/transactions/index.blade.php
```blade
<!DOCTYPE html>
<html>
<head>
    <title>Transactions</title>
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
</head>
<body>
    <h1>My Transactions</h1>
    @if(session('success'))
        <div class="alert alert-success">{{ session('success') }}</div>
    @endif
    @if($transactions->count())
        <ul>
            @foreach($transactions as $transaction)
                <li>{{ $transaction->description }}: ${{ $transaction->amount }}</li>
            @endforeach
        </ul>
    @else
        <p>No transactions found.</p>
    @endif
    <form method="POST" action="{{ route('transactions.store') }}">
        @csrf
        <input type="text" name="description" placeholder="Description" required>
        <input type="number" name="amount" step="0.01" placeholder="Amount" required>
        <button type="submit">Add Transaction</button>
    </form>
</body>
</html>
```

## Additional Tips for Your Laravel Journey
- **React to Laravel**: Blade is like JSX; controllers are like React’s logic layer; Eloquent is like a typed ORM for your PHP database queries.
- **Modularity**: Structure controllers and models like your React components or PHP classes for reusability.
- **CLI Workflow**: Use `php artisan` like your custom CLI tools for automation.
- **Next Steps**: Add API routes (`routes/api.php`) to integrate with a React frontend, or use Laravel’s Livewire for React-like interactivity.
- **Resources**: Check Laravel’s docs (laravel.com) or Laracasts for tutorials, similar to React’s official docs.
