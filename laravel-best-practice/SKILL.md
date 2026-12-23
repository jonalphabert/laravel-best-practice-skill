---
name: laravel-best-practice
description: >
  Panduan Laravel dan Livewire untuk membuat, mengubah, me-review, dan me-refactor kode. Gunakan untuk tugas arsitektur, validasi, otorisasi, query database, raw SQL, performa, integrasi API, testing, dan Blade.
---

# Laravel Best Practice

**Target:** Laravel 11+ dan PHP 8.3+.

Sebelum mengubah kode, periksa versi Laravel, PHP, Livewire, database, dan dependency yang digunakan project. Untuk versi di luar target, verifikasi kompatibilitas sebelum menerapkan aturan.

Cek versi di `composer.json` / `composer.lock` (laravel/framework, livewire/livewire, php) dan driver database di `config/database.php`.

## Prinsip Utama

1. Baca instruksi, kode terkait, dan pola project sebelum mengubahnya.
2. Terapkan hanya aturan yang relevan dengan task.
3. Utamakan keamanan, otorisasi, dan integritas data.
4. Pertahankan kontrak dan perilaku existing kecuali diminta berubah.
5. Gunakan kembali komponen dan abstraksi yang sudah ada.
6. Hindari package, layer, dan refactor yang tidak diperlukan.
7. Jalankan pengecekan yang relevan dan laporkan keterbatasannya.

## Aturan Kritis

- Validasi input dan lakukan otorisasi pada sisi server.
- Gunakan binding untuk nilai dinamis dalam raw SQL.
- Gunakan allowlist untuk identifier dan sorting SQL dinamis.
- Jangan tampilkan atau mencatat credential dan data sensitif.
- Gunakan transaction untuk operasi tulis yang saling bergantung pada koneksi database yang sama.
- Lindungi model dari mass assignment (`$fillable`), jangan `$guarded = []`
  dengan `$request->all()`.
- Escape output Blade; gunakan `{!! !!}` hanya untuk HTML yang sudah disanitasi.

## Referensi Berdasarkan Tugas

Baca file berikut saat mengerjakan atau me-review area terkait:

| Tugas | Referensi |
|---|---|
| Controller, service, struktur | `references/architecture.md` |
| Validasi dan otorisasi | `references/validation-authorization.md` |
| Eloquent, raw SQL, CTE, migration | `references/database-queries.md` |
| Konfigurasi dan keamanan | `references/security.md` |
| Komponen Livewire | `references/livewire.md` |
| Queue, cache, pagination, performa | `references/performance.md` |
| Integrasi API eksternal | `references/external-api.md` |
| Test dan verifikasi | `references/testing.md` |
| Blade, komponen, CSS/JS | `references/blade-ui.md` |

Untuk tugas yang mencakup beberapa area, baca semua referensi yang relevan. Terapkan pengecualian dan periksa catatan versi sebelum menggunakan contoh kode.

## Saat Review
Cek urut: otorisasi → validasi → query (N+1, binding) → transaction → error handling → test. Laporkan temuan dengan prioritasnya.