<h1 align="Center">Intellectuals</h1>

<p>An online library app.</p>

<h2 align="left">Description</h2>

<p>This is a program I created using laravel and tailwindcss for a school project about library app.</p>

<h2 align="left">Requirements</h2>

- <h3>PHP (^8.3 with activated extensions, such as `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`, and `gd`)</h3>

- <h3>Composer and Node.js + npm</h3>

- <h3>Mysql / MariaDB (like XAMPP) that activated</h3>

<h2 align="left">How to run</h2>

- <h3>Install dependencies</h3>

```bash
composer install
npm install
```

- <h3>Copy .env.example and generate the key</h3>

```bash
php artisan key:generate
```

- <h3>Configure database in .env</h3>

<p>Create empty database in phpMyAdmin named library_db or something and adjust it in .env</p>

```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=library_db
DB_USERNAME=root
DB_PASSWORD=
```

- <h3>Run the migration, seeder, and storage link</h3>

```bash
php artisan migrate:fresh --seed
php artisan storage:link
```

- <h3>Developer mode</h3>

<p>Run this</p>

```bash
npm run dev
```

<p>And this in other terminal</p>

```bash
php artisan serve
```