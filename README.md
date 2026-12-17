# Help Queue

A queue students use to ask for help during practical sessions (Laravel, Web Frameworks TPs 1 to 3).

## Requirements

PHP 8.4 or newer, Composer, Node.js (LTS) and Git. On Windows and macOS, [Laravel Herd](https://herd.laravel.com) installs PHP, Composer and Node.js.

## Installation

```bash
git clone https://github.com/arijbouhlel-sys/help-queue.git help-queue
cd help-queue
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
composer run dev
```

The database file (`database/database.sqlite`) is not in Git: the `migrate` command offers to create it, answer **yes**.

Then open http://localhost:8000. Keep the terminal running `composer run dev` open.

If `composer run dev` keeps printing `Failed to listen on 127.0.0.1:8000`, stop it with Ctrl+C and run `php artisan serve --no-reload` instead.

## Pages

| Address | Page |
|---------|------|
| `/tickets` | the queue (being helped, waiting, solved count) |
| `/tickets/create` | form to join the queue |
| `/tickets/{id}` | a ticket: status buttons, position in the queue, delete |
| `/topics/{id}` | every ticket of a topic |
| `/queue.json` | the waiting tickets as JSON |

To start again from fresh test data: `php artisan migrate:fresh --seed` (deletes all data).
