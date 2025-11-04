# **ELOQUENT ORM CHEAT SHEET**  
**Laravel 11 — Blog Project (Migrations • Models • Relations • Seeders • CRUD)**  
*Clear, Structured, Production-Ready — Explained for Developers*

---

## **OVERVIEW: ELOQUENT ORM IN A NUTSHELL**

| Concept | Purpose | Laravel Tool |
|--------|--------|-------------|
| **Migration** | Versioned DB schema | `php artisan make:migration` |
| **Model** | Table → PHP Class | `php artisan make:model` |
| **Factory** | Fake data blueprint | `make:factory` |
| **Seeder** | Insert data in order | `make:seeder` |
| **Tinker** | Interactive REPL | `php artisan tinker` |

---

## **1. MIGRATIONS & MODELS (2.1.1)**

### **Create Migration**
```bash
php artisan make:migration create_articles_table
```

### **Key Migration Syntax**

```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();                                           // PK: bigIncrements
    $table->foreignId('user_id')->constrained()->cascadeOnDelete(); // FK + cascade
    $table->string('title', 180);
    $table->string('slug', 200)->unique();                 // Unique index
    $table->text('excerpt')->nullable();
    $table->longText('content')->nullable();
    $table->timestamps();                                   // created_at, updated_at
});
```

> **Best Practice**: Always use `constrained()` + `cascadeOnDelete()` for referential integrity.

---

### **Pivot Table: `article_tag`**

```php
Schema::create('article_tag', function (Blueprint $table) {
    $table->foreignId('article_id')->constrained()->cascadeOnDelete();
    $table->foreignId('tag_id')->constrained()->cascadeOnDelete();
    $table->primary(['article_id', 'tag_id']); // Composite PK
});
```

---

### **Model: `Article.php`**

```php
class Article extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id', 'title', 'slug', 'excerpt', 'content'
    ];

    // Optional: Guarded alternative
    // protected $guarded = ['id'];
}
```

> **$fillable**: Mass assignment protection (whitelist)  
> **$guarded**: Blacklist (less secure)

---

## **2. ELOQUENT RELATIONSHIPS (2.1.2)**

| Relation | Method | Inverse | Example |
|--------|--------|--------|--------|
| **One-to-Many** | `hasMany()` | `belongsTo()` | `User → Articles` |
| **Many-to-Many** | `belongsToMany()` | `belongsToMany()` | `Article ↔ Tag` |

---

### **User → Articles (1-n)**

```php
// app/Models/User.php
public function articles()
{
    return $this->hasMany(Article::class);
}
```

```php
// app/Models/Article.php
public function user()
{
    return $this->belongsTo(User::class);
}
```

---

### **Article ↔ Tag (n-n)**

```php
// Article.php
public function tags()
{
    return $this->belongsToMany(Tag::class);
}
```

```php
// Tag.php
public function articles()
{
    return $this->belongsToMany(Article::class);
}
```

---

### **Eager Loading (Fix N+1)**

```php
$articles = Article::with(['user', 'tags'])->get();
```

> **Without `with()`** → 1 + N queries  
> **With `with()`** → 3 queries max

---

### **Count Related Records**

```php
Article::withCount('tags')->get();
// → $article->tags_count
```

---

### **Tinker Verification**

```php
>>> $u = User::first();
>>> $u->articles()->count();

>>> $a = Article::with('tags')->first();
>>> $a->tags->pluck('name');

>>> Tag::withCount('articles')->get();
```

---

## **3. FACTORIES & SEEDERS (2.1.3)**

### **Generate Factory**

```bash
php artisan make:factory ArticleFactory --model=Article
```

---

### **UserFactory**

```php
return [
    'name' => fake()->name(),
    'email' => fake()->unique()->safeEmail(),
    'email_verified_at' => now(),
    'password' => bcrypt('password'),
    'remember_token' => Str::random(10),
];
```

---

### **TagFactory**

```php
$name = fake()->unique()->word();
return [
    'name' => ucfirst($name),
    'slug' => Str::slug($name),
];
```

---

### **ArticleFactory**

```php
$title = fake()->unique()->sentence(4);
return [
    'user_id' => User::inRandomOrder()->value('id') ?? 1,
    'title' => $title,
    'slug' => Str::slug($title),
    'excerpt' => fake()->sentence(12),
    'content' => fake()->paragraphs(3, true),
];
```

---

### **Seeders**

```php
// UserSeeder.php
User::factory()->count(5)->create();

// TagSeeder.php
Tag::factory()->count(10)->create();

// ArticleSeeder.php
Article::factory()->count(20)->create();
```

---

### **Pivot Seeder: Link Articles ↔ Tags**

```php
$tagIds = Tag::pluck('id');

Article::all()->each(function ($article) use ($tagIds) {
    $article->tags()->sync(
        $tagIds->random(rand(1, 4))->all()
    );
});
```

> `sync()` → Replace all pivot records  
> `attach()` → Add without removing  
> `detach()` → Remove

---

### **Run Everything**

```bash
php artisan migrate:fresh --seed
```

---

## **4. CRUD OPERATIONS (2.1.4)**

| Operation | Code | Notes |
|---------|------|-------|
| **Create** | `Article::create($data)` | Uses `$fillable` |
| | `$a = new Article; $a->save();` | Manual |
| **Read** | `Article::all()` | All records |
| | `Article::find(1)` | By PK |
| | `Article::where(...)->get()` | Filtered |
| **Update** | `$a->update([...])` | Mass update |
| | `$a->title = '...'; $a->save();` | Manual |
| **Delete** | `$a->delete()` | Hard delete |
| | `softDeletes()` in migration → `$a->forceDelete()` | Permanent |

---

### **Advanced Queries**

```php
// Latest 5 articles
Article::latest()->take(5)->get();

// Select specific columns
Article::select('id', 'title')->get();

// Group by user + count
Article::selectRaw('user_id, COUNT(*) as total')
       ->groupBy('user_id')->get();
```

---

### **Custom Scope (Reusable Query)**

```php
// In Article.php
public function scopePublished($query)
{
    return $query->whereNotNull('published_at');
}

public function scopeRecent($query)
{
    return $query->orderBy('created_at', 'desc')->take(5);
}
```

**Usage:**
```php
Article::published()->recent()->get();
```

---

## **ONE-LINER COMMANDS**

```bash
# Full reset + seed
php artisan migrate:fresh --seed

# Create model + migration + factory + seeder
php artisan make:model Article -mfs

# Enter interactive console
php artisan tinker
```

---

## **TINKER QUICK TESTS**

```php
User::count();                     // → 5
Article::count();                  // → 20+
Tag::count();                      // → 10

Article::first()->user->name;      // Author name
Article::first()->tags->pluck('name');

User::withCount('articles')->first()->articles_count;
```

---

## **DATA FLOW VISUAL**

```
[User] 1 ←→ n [Article] n ←→ n [Tag]
   ↓          ↓
hasMany()   belongsTo()
          belongsToMany()
```

---

## **BEST PRACTICES SUMMARY**

| Rule | Why |
|------|-----|
| Always use `constrained()` on `foreignId` | Auto FK + index |
| Use `cascadeOnDelete()` | Prevent orphan records |
| Prefer `$fillable` over `$guarded` | Safer mass assignment |
| Use `with()` to avoid N+1 | Performance |
| Use `sync()` in seeders | Idempotent pivot data |
| Use `migrate:fresh --seed` in dev | Clean, repeatable state |

---

