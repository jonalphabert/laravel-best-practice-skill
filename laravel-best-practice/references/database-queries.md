# Database dan Query

Panduan untuk Eloquent, Query Builder, raw SQL, CTE, migration, dan index.
Target: Laravel 11+, PHP 8.3+.

## Daftar Aturan

| Prioritas | Aturan | Bagian |
|---|---|---|
| CRITICAL | Gunakan binding untuk nilai dinamis di raw SQL | [Binding](#binding) |
| CRITICAL | Gunakan allowlist untuk kolom dan sorting dinamis | [Allowlist](#allowlist) |
| CRITICAL | Lindungi model dari mass assignment | [Mass Assignment](#mass-assignment) |
| CRITICAL | Gunakan transaction untuk operasi tulis yang saling bergantung | [Transaction](#transaction) |
| HIGH | Cegah query N+1 dengan eager loading | [N+1](#n1) |
| HIGH | Ubah skema hanya lewat migration baru | [Migration](#migration) |
| HIGH | Beri index pada kolom yang sering difilter atau diurutkan | [Index](#index) |
| HIGH | Proses data besar secara bertahap | [Data Besar](#data-besar) |
| MEDIUM | Urutan pilihan: Eloquent → Query Builder → raw SQL | [Pilihan Query](#pilihan-query) |
| MEDIUM | Pertimbangkan CTE untuk query bertingkat yang sulit dibaca | [CTE](#cte) |

---

## Binding

**Prioritas:** CRITICAL

**Kenapa:** Input yang disisipkan langsung ke string SQL membuka celah SQL injection.

### Bad
```php
DB::select("SELECT * FROM users WHERE email = '{$request->email}'");

User::whereRaw("price > {$request->min_price}")->get();
```

### Good
Raw SQL penuh: gunakan **named binding** (default).
```php
DB::select(
    'SELECT * FROM orders WHERE user_id = :user_id AND status = :status',
    ['user_id' => $userId, 'status' => $status],
);
```

Method `*Raw()` di query builder: gunakan **positional binding** (`?`).
```php
Order::where('user_id', $userId)
    ->whereRaw('total > ?', [$minTotal])
    ->get();
```

### Pengecualian
Nama kolom, tabel, dan arah sorting tidak bisa di-binding. Gunakan [Allowlist](#allowlist).

### Catatan
- Jangan campur named dan positional binding dalam satu query.
- Setiap named binding hanya boleh muncul sekali. Jika nilai yang sama dipakai dua kali, beri nama berbeda (`:created_since`, `:updated_since`).
- Key array boleh ditulis tanpa titik dua: `['user_id' => $id]`.

---

## Allowlist

**Prioritas:** CRITICAL

**Kenapa:** Nama kolom, arah sorting, dan nama tabel tidak bisa di-binding. Kalau diambil langsung dari request, nilainya bisa disalahgunakan.

### Bad
```php
User::orderBy($request->sort, $request->direction)->get();

User::orderByRaw("{$request->sort} {$request->direction}")->get();
```

### Good
```php
$sortable = ['name', 'email', 'created_at'];

$sort = in_array($request->input('sort'), $sortable, true)
    ? $request->input('sort')
    : 'created_at';

$direction = $request->input('direction') === 'asc' ? 'asc' : 'desc';

User::orderBy($sort, $direction)->get();
```

Atau validasi di Form Request:
```php
'sort' => ['nullable', Rule::in(['name', 'email', 'created_at'])],
'direction' => ['nullable', Rule::in(['asc', 'desc'])],
```

---

## Mass Assignment

**Prioritas:** CRITICAL

**Kenapa:** Tanpa perlindungan, pengguna bisa mengirim field tambahan (misalnya `is_admin`) dan mengubah data yang seharusnya tidak boleh diubah.

### Bad
```php
class User extends Model
{
    protected $guarded = [];
}

User::create($request->all());
```

### Good
```php
class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];
}

User::create($request->validated());
```

Field sensitif diisi secara eksplisit:
```php
$user->is_admin = true;
$user->save();
```

### Pengecualian
`$guarded = []` boleh dipakai jika data **tidak pernah** berasal langsung dari request, misalnya model internal yang hanya diisi oleh seeder atau job.

### Catatan versi
Aktifkan `Model::preventSilentlyDiscardingAttributes(! app()->isProduction())` di `AppServiceProvider` agar field yang tidak ada di `$fillable` langsung ketahuan saat development.

---

## Transaction

**Prioritas:** CRITICAL

**Kenapa:** Jika salah satu operasi gagal di tengah jalan, data bisa tersimpan setengah dan menjadi tidak konsisten.

### Bad
```php
$order = Order::create($data);
$order->items()->createMany($items);
$product->decrement('stock', $qty); // gagal → order sudah tersimpan tanpa stok berkurang
```

### Good
```php
DB::transaction(function () use ($data, $items, $product, $qty) {
    $order = Order::create($data);
    $order->items()->createMany($items);
    $product->decrement('stock', $qty);
});
```

Untuk mencegah race condition pada data yang sama:
```php
DB::transaction(function () use ($productId, $qty) {
    $product = Product::lockForUpdate()->findOrFail($productId);

    if ($product->stock < $qty) {
        throw new InsufficientStockException();
    }

    $product->decrement('stock', $qty);
});
```

### Pengecualian
- Satu operasi tulis tunggal tidak perlu transaction.
- Transaction hanya berlaku pada **satu koneksi database**. Operasi ke koneksi lain atau ke layanan eksternal tidak ikut di-rollback.

### Catatan
- Jangan panggil API eksternal, kirim email, atau upload file di dalam transaction. Lakukan setelah commit.
- Untuk job dan event, gunakan `->afterCommit()`, interface `ShouldDispatchAfterCommit`, atau `'after_commit' => true` di `config/queue.php`.

---

## N+1

**Prioritas:** HIGH

**Kenapa:** Mengakses relasi di dalam loop tanpa eager loading menjalankan satu query untuk setiap item.

### Bad
```php
$posts = Post::all();

foreach ($posts as $post) {
    echo $post->author->name; // 1 query per post
}
```

### Good
```php
$posts = Post::with('author')->get();

// Hanya kolom yang dibutuhkan (sertakan foreign key):
$posts = Post::with('author:id,name')->get();

// Hanya butuh jumlah:
$posts = Post::withCount('comments')->get();

// Model sudah terlanjur diambil:
$posts->load('author');
```

### Catatan versi
Aktifkan deteksi lazy loading di `AppServiceProvider::boot()`:
```php
Model::preventLazyLoading(! app()->isProduction());
```
Atau `Model::shouldBeStrict(! app()->isProduction())` untuk mengaktifkan sekaligus pengecekan lazy loading, atribut yang dibuang, dan atribut yang tidak ada.

---

## Migration

**Prioritas:** HIGH

**Kenapa:** Perubahan skema di luar migration tidak tercatat, tidak bisa diulang di environment lain, dan tidak bisa di-rollback.

### Bad
- Mengubah tabel langsung lewat phpMyAdmin, TablePlus, atau SQL manual.
- Mengedit file migration yang sudah dijalankan di production.

### Good
```bash
php artisan make:migration add_status_to_orders_table
```

```php
public function up(): void
{
    Schema::table('orders', function (Blueprint $table) {
        $table->string('status')->default('pending')->after('total');
    });
}

public function down(): void
{
    Schema::table('orders', function (Blueprint $table) {
        $table->dropColumn('status');
    });
}
```

### Pengecualian
Migration yang **belum** pernah dijalankan di environment bersama (staging atau production) boleh diedit.

### Catatan versi
Mulai Laravel 11, `->change()` **tidak** mempertahankan modifier lama. Tulis ulang semua modifier yang ingin dipertahankan:
```php
// Sebelumnya: $table->integer('votes')->unsigned()->default(1);
$table->bigInteger('votes')->unsigned()->default(1)->change();
```
Package `doctrine/dbal` juga tidak diperlukan lagi.

---

## Index

**Prioritas:** HIGH

**Kenapa:** Query yang memfilter, mengurutkan, atau melakukan join pada kolom tanpa index akan melambat seiring data bertambah.

### Good
```php
Schema::table('orders', function (Blueprint $table) {
    $table->index('status');
    $table->index(['user_id', 'created_at']); // composite: urutan kolom penting
});
```

Foreign key:
```php
$table->foreignId('user_id')->constrained()->cascadeOnDelete();
```

### Pengecualian
- Jangan memberi index pada setiap kolom, karena index memperlambat insert dan update.
- Kolom dengan variasi nilai sangat sedikit (misalnya boolean) jarang diuntungkan oleh index tunggal.

### Catatan
- MySQL otomatis membuat index untuk foreign key, sedangkan PostgreSQL **tidak**. Di PostgreSQL, tambahkan index secara manual.
- Composite index `['user_id', 'created_at']` bisa dipakai untuk query `WHERE user_id = ?`, tapi tidak untuk `WHERE created_at = ?` saja.
- Verifikasi dengan `EXPLAIN` atau `->explain()` jika ragu.

---

## Data Besar

**Prioritas:** HIGH

**Kenapa:** `->get()` atau `::all()` pada tabel besar memuat semua baris ke memori dan bisa membuat proses kehabisan memori.

### Bad
```php
User::all()->each(fn ($user) => $user->notify(new Newsletter));
```

### Good
```php
// Proses per batch, aman walaupun data diubah di dalam loop
User::where('subscribed', true)
    ->chunkById(500, function ($users) {
        foreach ($users as $user) {
            $user->notify(new Newsletter);
        }
    });

// Iterasi satu per satu dengan memori rendah
foreach (User::where('subscribed', true)->lazyById(500) as $user) {
    // ...
}
```

### Catatan
- Gunakan `chunkById()` atau `lazyById()` daripada `chunk()` jika kolom yang difilter ikut diubah di dalam loop. `chunk()` bisa melewatkan baris.
- `cursor()` paling hemat memori, tapi tidak mendukung eager loading.
- Untuk tampilan daftar data, gunakan pagination, bukan chunk.

---

## Pilihan Query

**Prioritas:** MEDIUM

**Kenapa:** Eloquent paling mudah dibaca dan dirawat. Raw SQL paling fleksibel, tapi paling rawan kesalahan.

### Urutan pilihan
1. **Eloquent**: CRUD, relasi, scope.
2. **Query Builder**: agregasi, laporan, join kompleks tanpa perlu model.
3. **Raw SQL**: fitur khusus database (CTE, window function) atau query yang terlalu rumit untuk builder.

### Good
```php
// Query Builder untuk laporan
$report = DB::table('orders')
    ->selectRaw('DATE(created_at) AS date, SUM(total) AS revenue')
    ->where('created_at', '>=', $since)
    ->groupByRaw('DATE(created_at)')
    ->orderBy('date')
    ->get();
```

### Catatan
- `DB::select()` mengembalikan array `stdClass`, bukan model.
- Jika butuh model dari raw SQL, gunakan `User::fromQuery($sql, $bindings)`.
- Raw SQL tetap wajib memakai [Binding](#binding).

---

## CTE

**Prioritas:** MEDIUM

**Kenapa:** CTE (`WITH ...`) memecah query bertingkat menjadi bagian bernama, sehingga lebih mudah dibaca daripada subquery bersarang.

### Bad
```php
DB::select('
    SELECT u.id, u.name, t.total
    FROM users u
    JOIN (
        SELECT user_id, SUM(total) AS total
        FROM orders
        WHERE created_at >= ?
        GROUP BY user_id
    ) t ON t.user_id = u.id
    WHERE t.total > ?
', [$since, $min]);
```

### Good
```php
DB::select(<<<'SQL'
    WITH order_totals AS (
        SELECT user_id, SUM(total) AS total
        FROM orders
        WHERE created_at >= :since
        GROUP BY user_id
    )
    SELECT u.id, u.name, t.total
    FROM users u
    JOIN order_totals t ON t.user_id = u.id
    WHERE t.total > :min
    ORDER BY t.total DESC
    SQL, ['since' => $since, 'min' => $min]);
```

### Pengecualian
- Subquery satu tingkat yang sederhana tidak perlu diubah menjadi CTE.
- Jika project tidak memakai raw SQL sama sekali, jangan memperkenalkan CTE hanya demi kerapian.

### Catatan versi
- Dukungan database: MySQL 8.0+, MariaDB 10.2+, PostgreSQL, SQLite 3.8.3+, SQL Server. Cek versi database project sebelum memakai CTE.
- Query Builder Laravel tidak punya method CTE bawaan. Gunakan raw SQL atau package `staudenmeir/laravel-cte` jika project sudah memakainya.
- CTE tidak selalu lebih cepat. Bandingkan dengan `EXPLAIN` untuk query yang berat.