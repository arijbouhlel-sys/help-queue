# TP1 answers

## Question 1
`.env` holds the local configuration and the secrets (the `APP_KEY`, database passwords, API keys). It is different on every machine and must never be published, so it is listed in `.gitignore`; `.env.example` is committed instead as a template.
`vendor/` holds the PHP packages downloaded by Composer. It is large and can be rebuilt at any time with `composer install` from `composer.json` / `composer.lock`, so there is no reason to version it.

## Exercise 2: discovering the project

| File | Information |
|------|-------------|
| `routes/web.php` | `Route::view('/', 'welcome')->name('home');` (the sheet's version is `Route::get('/', function () { return view('welcome'); });`) |
| `.env` | `DB_CONNECTION=sqlite` |
| `database/migrations/` | 3 migrations (users, cache, jobs) |
| `app/Models/User.php` | `#[Fillable(['name', 'email', 'password'])]`: `name`, `email`, `password` |

## Question 2
`/helo` gives a **404 Not Found** error. No route matches the address `/helo` (only `/hello` is defined), and Laravel answers 404 when no route matches the requested URL.

## Question 3
`/hello/a/b` gives a 404. The parameter `{name}` matches a single URL segment: it stops at `/`. `/hello/a/b` has two segments after `/hello`, so it matches neither `/hello` nor `/hello/{name}`.

## Question 4
The page shows the text `Hello <marquee>Bob!` literally: the tag is not interpreted, nothing scrolls. In the page source it appears as `&lt;marquee&gt;Bob`. `{{ }}` escapes the value with `htmlspecialchars` before printing it, so a user cannot inject HTML or JavaScript into the page (protection against XSS).

## Question 5
The table has **7 columns**: `id`, `name`, `topic`, `description`, `status`, `created_at`, `updated_at`.
I did not write `created_at` and `updated_at` myself: they were created by the line `$table->timestamps();`. (`id` also comes from a helper, `$table->id();`, which creates an auto-increment primary key.)

## Question 6
```
Illuminate\Database\Eloquent\MassAssignmentException Add [name] to fillable property to allow mass assignment on [App\Models\Ticket].
```

## Question 7
My ticket (Arij) has **number 4**, it is last. The controller sorts with `orderBy('created_at')`, so the oldest ticket comes first and mine, created last, comes at the end. The number is `$loop->iteration`, the position of the ticket in the loop (1, 2, 3, 4), not its id.
