# Money Management API

A Laravel 12 backend for recording expenses in Indonesian rupiah. A client can submit line items directly or upload a receipt. Both paths save the expense against the signed-in user and update their remaining salary balance.

[Flutter client](https://github.com/clozers/money-management-mobile) · [API routes](routes/api.php) · [Transaction code](app/Http/Controllers/TransaksiController.php) · [Portfolio](https://clozers.github.io/#money-management)

## How an expense is recorded

| Input | What the API does |
| --- | --- |
| Manual entry | Validates the category, total and optional items, then saves the expense and adjusts the balance inside a database transaction. |
| Receipt image | Sends a JPEG or PNG to Gemini for item extraction. A keyword rule selects a category and the controller saves the extracted expense. |
| Profile update | Stores monthly salary and payday. The client can request a balance reset separately. |

The [receipt handler](app/Http/Controllers/ScantransaksiController.php) writes the result directly. Check the saved amount after a scan. OCR can misread prices, and uploading the same receipt again may record another expense. Use synthetic receipts while testing. The image goes to an external service and a copy is stored on the public disk.

## Local setup

Use Composer 2 and a PHP version compatible with [composer.lock](composer.lock) with PDO SQLite enabled. The application declares PHP 8.2 or later. No frontend build is required for the JSON API.

```sh
git clone https://github.com/clozers/api-money-management.git
cd api-money-management
composer install
php -r "copy('.env.example', '.env'); touch('database/database.sqlite');"
php artisan key:generate
php artisan migrate
```

### Prepare a fresh SQLite demo

The [migrations](database/migrations) currently omit three fields used by the controllers. The category seeder also lacks the namespace expected by `DatabaseSeeder`. For a **new, empty SQLite database only**, run the following SQL once in `database/database.sqlite` using a SQLite editor. Skip it on databases that already contain these fields or categories.

```sql
ALTER TABLE users ADD COLUMN sisa_gaji INTEGER NOT NULL DEFAULT 0;
ALTER TABLE pengeluarans ADD COLUMN judul VARCHAR(255);
ALTER TABLE pengeluarans ADD COLUMN catatan TEXT;

INSERT INTO kategori_pengeluarans (id, nama_kategori) VALUES
  (1, 'Makanan & Minuman'), (2, 'Transportasi'), (3, 'Hiburan');
```

These three IDs match the scanner's mappings. Set `GEMINI_API_KEY` in your local `.env` only if testing receipt recognition. Keep the key out of version control. Start the server with `php artisan serve`.

## First transaction

1. Send `POST /api/registrasi` with `name`, `email`, `password` and `password_confirmation`. For an existing account, use `POST /api/login` with email and password.
2. Use the returned `token` as a Bearer token. Check `GET /api/kategori` for a valid category ID. Set a salary and reset the balance if you want to test the deduction against a nonzero amount.
3. In a Bash terminal with `TOKEN` set to that local token, try a manual expense.

```sh
curl http://127.0.0.1:8000/api/transaksi \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"judul":"Lunch","kategori_id":1,"total":24000,"items":[{"nama":"Nasi","qty":2,"harga":12000}]}'
```

The response includes `pengeluaran` with its items and category, plus the updated `sisa_gaji`. The client supplies the total, so check that it matches the sum of the line items.

For example, with a starting balance of Rp3,000,000, the local SQLite test above returned HTTP 200 and this subset of the response.

```json
{
  "success": true,
  "pengeluaran": {
    "judul": "Lunch",
    "total": 24000,
    "items": [{"nama": "Nasi", "qty": 2, "harga": 12000}]
  },
  "sisa_gaji": 2976000
}
```

## Endpoint reference

All paths below start with `/api` and require a Laravel Sanctum Bearer token.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/home` | Spending summary |
| GET, PUT | `/user` | View or edit profile, salary and payday |
| POST | `/user/reset-gaji` | Reset the remaining salary |
| GET, POST | `/transaksi` | List or create expenses |
| PUT, DELETE | `/transaksi/{id}` | Edit or remove an expense |
| GET, POST | `/kategori` | List or create categories |
| GET, PUT, DELETE | `/kategori/{id}` | View, edit or remove a category |
| POST | `/scan-transaksi` | Multipart upload with `nota` and optional `catatan` |
| POST | `/logout` | Revoke the current token |

## My contribution

I implemented [transaction and item handling](https://github.com/clozers/api-money-management/commit/a488faa), [API routing](https://github.com/clozers/api-money-management/commit/ab16351) and [salary balance updates](https://github.com/clozers/api-money-management/commit/6cf584d).
