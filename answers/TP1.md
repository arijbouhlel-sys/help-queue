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

## Bonus
Added the route `/tickets/{ticket}`, the method `show(Ticket $ticket)` in `TicketController` and the view `tickets/show.blade.php` (name, topic, description, `created_at->diffForHumans()`). Each name in the list is a link to its page.
`/tickets/999` answers **404 Not Found**: with route model binding, Laravel looks for the ticket with id 999 before calling `show()`; it does not exist, so Laravel stops and returns 404 itself.

## Final questions

### 1. Which files does a request to `/tickets` go through, and in which order?
1. `public/index.php` (entry point, boots the application from `bootstrap/app.php`);
2. `routes/web.php`: the route `/tickets` points to `TicketController@index`;
3. `app/Http/Controllers/TicketController.php`: `index()` asks the model for the tickets;
4. `app/Models/Ticket.php`: Eloquent runs the SQL query on the database `database/database.sqlite` (table `tickets`);
5. `resources/views/tickets/index.blade.php`: the view displays the tickets;
6. `resources/views/layouts/app.blade.php`: the layout that the view extends wraps the content; the HTML is sent back to the browser.

### 2. What is a migration for? Why is it better than a table created by hand?
A migration describes the structure of the database (creating or changing a table) in PHP code. It is versioned in Git with the rest of the project, so every developer and every server gets exactly the same tables by running `php artisan migrate`, in the right order, and changes can be undone (`down()`). A table created by hand exists only on one machine, nobody else knows how to reproduce it and its history is lost.

### 3. Why did `Ticket::create(...)` fail before you added `$fillable`?
Because of mass-assignment protection: `create()` fills many attributes at once from an array, and Eloquent refuses by default any attribute that is not explicitly allowed. This prevents a user from sending extra fields (for example `status` or `is_admin`) in a form and having them saved. `$fillable` lists the fields that may be filled that way.
