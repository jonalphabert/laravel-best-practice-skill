# Validasi dan Otorisasi

Panduan untuk validasi input, Form Request, Policy, Gate, upload file,
dan validasi di Livewire.
Target: Laravel 11+, PHP 8.3+, Livewire 3+.

## Daftar Aturan

| Prioritas | Aturan | Bagian |
|---|---|---|
| CRITICAL | Validasi semua input di sisi server dan pakai hanya data tervalidasi | [Validasi Server](#validasi-server) |
| CRITICAL | Tempatkan semua validasi di Form Request, bukan di controller | [Form Request](#form-request) |
| CRITICAL | Validasi dan otorisasi setiap action Livewire | [Livewire](#livewire) |
| CRITICAL | Validasi upload file dan simpan dengan nama acak | [Upload File](#upload-file) |
| HIGH | Abaikan record sendiri pada rule `unique` saat update | [Unique saat Update](#unique-saat-update) |
| MEDIUM | Gunakan rule bawaan Laravel daripada logika manual | [Rule Bawaan](#rule-bawaan) |
| MEDIUM | Gunakan pesan dan nama atribut yang sesuai bahasa project | [Pesan Validasi](#pesan-validasi) |

---

## Validasi Server

**Prioritas:** CRITICAL

**Kenapa:** Validasi di browser (HTML `required`, JavaScript) bisa dilewati.
Semua input, termasuk query string, route parameter, header, dan hidden field,
harus divalidasi di server.

### Bad
```php
public function store(Request $request)
{
    Post::create($request->all());
}

public function index(Request $request)
{
    return Post::where('status', $request->status)->paginate($request->per_page);
}
```

### Good
```php
public function store(StorePostRequest $request)
{
    Post::create($request->validated());
}

public function index(IndexPostRequest $request)
{
    $filters = $request->validated();

    return Post::query()
        ->when($filters['status'] ?? null, fn ($q, $status) => $q->where('status', $status))
        ->paginate($filters['per_page'] ?? 15);
}
```

```php
// app/Http/Requests/Post/IndexPostRequest.php
public function rules(): array
{
    return [
        'status' => ['nullable', Rule::enum(PostStatus::class)],
        'per_page' => ['nullable', 'integer', 'between:1,100'],
    ];
}
```

### Catatan
- Gunakan `$request->validated()` atau `$request->safe()->only([...])`,
  bukan `$request->all()` atau `$request->input()`.
- Batasi nilai seperti `per_page` agar pengguna tidak bisa meminta jutaan baris.

---

## Form Request

**Prioritas:** CRITICAL

**Kenapa:** Semua validasi berada di satu tempat, sehingga controller tetap
tipis dan aturannya bisa dipakai ulang serta diuji.

### Bad
```php
public function store(Request $request)
{
    $request->validate([
        'title' => 'required|max:255',
        'body' => 'required',
        // ...
    ]);
    // ...
}
```

### Good
```bash
php artisan make:request Post/StorePostRequest
```

```php
// app/Http/Requests/Post/StorePostRequest.php
class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Post::class);
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'body' => ['required', 'string'],
            'category_id' => ['required', 'integer', 'exists:categories,id'],
            'tags' => ['nullable', 'array', 'max:10'],
            'tags.*' => ['string', 'max:30'],
        ];
    }
}
```

### Struktur folder
```
app/Http/Requests/
├── Post/
│   ├── IndexPostRequest.php
│   ├── StorePostRequest.php
│   └── UpdatePostRequest.php
└── User/
    ├── StoreUserRequest.php
    └── UpdateUserRequest.php
```

Penamaan: `{Aksi}{Model}Request`, dengan aksi mengikuti method resource
controller (`Index`, `Store`, `Update`).

### Catatan
- Jangan gunakan `$request->validate()` atau `Validator::make()` di
  controller, termasuk untuk filter sederhana.
- Gunakan format array (`['required', 'string']`), bukan string dengan `|`,
  agar mudah digabung dengan rule object.
- Gunakan `prepareForValidation()` untuk normalisasi input sebelum
  divalidasi, misalnya trim atau mengubah format nomor telepon.
- Jika project sudah memakai struktur folder lain untuk Form Request,
  ikuti struktur tersebut.

---

## Livewire

**Prioritas:** CRITICAL

**Kenapa:** Setiap public property bisa diubah dari browser, dan setiap
public method bisa dipanggil langsung dari browser. Keduanya harus
diperlakukan seperti request HTTP biasa.

### Bad
```php
class EditPost extends Component
{
    public $postId;
    public $title;

    public function save()
    {
        Post::find($this->postId)->update(['title' => $this->title]);
    }
}
```

### Good
Validasi ditaruh di Form object:
```bash
php artisan livewire:form PostForm
```

```php
// app/Livewire/Forms/PostForm.php
use Livewire\Attributes\Validate;
use Livewire\Form;

class PostForm extends Form
{
    #[Validate('required|string|max:255')]
    public string $title = '';

    #[Validate('required|string')]
    public string $body = '';
}
```

Component hanya memanggil validasi dan otorisasi:
```php
// app/Livewire/EditPost.php
use Livewire\Attributes\Locked;

class EditPost extends Component
{
    #[Locked]
    public int $postId;

    public PostForm $form;

    public function save(): void
    {
        $post = Post::findOrFail($this->postId);

        Gate::authorize('update', $post);

        $post->update($this->form->validate());
    }
}
```

### Catatan versi
- `#[Locked]` mencegah property diubah dari browser. Gunakan untuk ID dan
  nilai lain yang tidak boleh diubah pengguna.
- Property bertipe model Eloquent (`public Post $post`) sudah dilindungi
  Livewire dari penggantian ID, tapi otorisasi aksi tetap wajib.
- Otorisasi di `mount()` saja tidak cukup. Lakukan di setiap method yang
  mengubah data.

---

## Upload File

**Prioritas:** CRITICAL

**Kenapa:** File yang tidak divalidasi bisa berisi script berbahaya,
berukuran sangat besar, atau menimpa file lain jika memakai nama asli.

### Bad
```php
$name = $request->file('avatar')->getClientOriginalName();
$request->file('avatar')->move(public_path('uploads'), $name);
```

### Good
```php
// app/Http/Requests/User/UpdateAvatarRequest.php
use Illuminate\Validation\Rules\File;

public function rules(): array
{
    return [
        'avatar' => ['required', File::image()->max(2 * 1024)], // KB
    ];
}
```

```php
// Controller
public function update(UpdateAvatarRequest $request)
{
    $path = $request->file('avatar')->store('avatars', 'public'); // nama acak
    // ...
}
```

Untuk dokumen:
```php
'document' => ['nullable', File::types(['pdf', 'docx'])->max(10 * 1024)],
```

### Catatan
- Jangan pernah memakai `getClientOriginalName()` sebagai nama file di
  disk. Jika nama asli perlu ditampilkan, simpan di kolom database.
- Dokumen privat (KTP, invoice) simpan di disk non-publik (`local` / `s3`)
  dan sajikan lewat controller yang memeriksa otorisasi, atau lewat
  `Storage::temporaryUrl()`.
- Batas ukuran juga dibatasi oleh `upload_max_filesize` dan `post_max_size`
  di PHP serta konfigurasi web server.

---

## Unique saat Update

**Prioritas:** HIGH

**Kenapa:** Tanpa mengabaikan record yang sedang diubah, rule `unique`
akan gagal saat pengguna menyimpan tanpa mengganti email-nya sendiri.

### Bad
```php
'email' => ['required', 'email', 'unique:users,email'],
```

### Good
```php
'email' => [
    'required',
    'email',
    Rule::unique('users', 'email')->ignore($this->route('user')),
],
```

### Catatan
- Jangan masukkan ID dari input pengguna ke `ignore()`. Ambil dari route
  model binding atau dari `$this->user()`.
- Untuk soft delete, tambahkan `->withoutTrashed()` jika data yang sudah
  dihapus boleh dipakai lagi.

---

## Rule Bawaan

**Prioritas:** MEDIUM

**Kenapa:** Rule bawaan Laravel sudah teruji dan konsisten, sedangkan
logika manual di controller mudah terlewat dan sulit diuji.

### Bad
```php
if (! in_array($request->status, ['draft', 'published'])) {
    return back()->withErrors(['status' => 'Status tidak valid']);
}
```

### Good
```php
'status' => ['required', Rule::enum(PostStatus::class)],
'password' => ['required', 'confirmed', Password::defaults()],
'published_at' => ['nullable', 'date', 'after_or_equal:today'],
```

Atur standar password sekali di `AppServiceProvider::boot()`:
```php
Password::defaults(fn () => app()->isProduction()
    ? Password::min(12)->mixedCase()->numbers()->uncompromised()
    : Password::min(8));
```

### Catatan
- `uncompromised()` memanggil API eksternal (Have I Been Pwned). Pastikan
  server bisa mengaksesnya.
- Untuk aturan yang dipakai berulang, buat rule object:
  `php artisan make:rule ValidPhoneNumber`.

---

## Pesan Validasi

**Prioritas:** MEDIUM

**Kenapa:** Pesan default berbahasa Inggris dan memakai nama field mentah
(`category_id`), sehingga membingungkan pengguna.

### Good
Di Form Request:
```php
public function attributes(): array
{
    return [
        'category_id' => 'kategori',
        'published_at' => 'tanggal terbit',
    ];
}

public function messages(): array
{
    return [
        'title.required' => 'Judul wajib diisi.',
    ];
}
```

### Catatan versi
- Laravel 11 tidak menyertakan folder `lang/` secara default. Jalankan
  `php artisan lang:publish`, lalu buat `lang/id/validation.php` dan
  set `APP_LOCALE=id` di `.env`.
- Ikuti bahasa yang sudah dipakai project. Jangan mengganti semua pesan
  ke bahasa lain tanpa diminta.