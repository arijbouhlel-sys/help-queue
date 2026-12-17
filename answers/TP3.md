# TP3 answers

## Question 1
The request is refused by `Rule::in(Ticket::STATUSES)`: Laravel redirects back to the ticket page and the status is **not** changed. The validation message is **`The selected status is invalid.`**
With the sheet's view exactly as given, this message is not visible, because `show.blade.php` has no `@error` block: the page just reloads with the same status. I added `@error('status') <br><small class="error">{{ $message }}</small> @enderror` inside the status form so the message is now displayed.

## Question 2
```
select * from "tickets" where "status" = ? order by "id" asc
```
The scope produces a `SELECT` of all columns of `tickets`, filtered on `status = 'waiting'` and sorted by `id` ascending (oldest first). The `?` is a placeholder: the value `'waiting'` is sent separately as a bound parameter (prepared statement), which protects against SQL injection.

(Step 2.5 check: after *Start helping* on ticket 3, Josianne appears under *Being helped*, ticket 1, finished in exercise 1, has left the list, *Waiting (6)*, and the page says *1 solved so far*.)

## Question 3
My ticket (*Arij Bouhlel*, id 10) shows **6 people ahead of you**. The *Waiting* section of the queue lists 7 tickets (Carolyne, Trace, Dane, Darion, Magali, Arij, Arij Bouhlel) and mine is number 7, so 6 people are indeed before me. The count only includes waiting tickets with a smaller id: Josianne (being helped) and ticket 1 (done) are not counted.

## Question 4
The badges now contain the whole topic as **JSON**, for example:
`{"id":3,"name":"Blade","created_at":"2026-12-17T22:48:15.000000Z","updated_at":"2026-12-17T22:48:15.000000Z"}`
The `topic` column no longer exists in the table. `$ticket->topic` now calls the `topic()` relationship (`belongsTo`), which returns a `Topic` model, not a string. When Blade prints an Eloquent model with `{{ }}`, the model is converted to a string with its JSON representation. To show only the name we must write `$ticket->topic->name`.

## Question 5
With an option changed to `99`, I get **`The selected topic id is invalid.`** It is produced by the rule **`exists:topics,id`** on `topic_id`: Laravel checks that a row with `id = 99` exists in the `topics` table; there are only 5 topics (ids 1 to 5), so the value is refused and nothing is saved.

## Question 6
I clicked the first badge of the queue, **Blade** (`/topics/3`): the page says **1 ticket**. (The other topics in my database: Git 1 ticket, Laravel 3 tickets, Database 3 tickets, Setup 1 ticket; the seeder picks topics at random, so these numbers change after each `migrate:fresh --seed`.) The topic page lists every ticket of the topic through `$topic->tickets()`, whatever its status.

## Question 7
The list contains **9 items** (the 8 seeded tickets plus the one I added in exercise 5, all with status `waiting`), sent with `Content-Type: application/json`. Laravel converts the returned Eloquent collection to JSON by itself.
Each item has a `topic` object (loaded by `with('topic')`) with the fields **`id`, `name`, `created_at`, `updated_at`**, for example:
```json
"topic": { "id": 3, "name": "Blade", "created_at": "2026-12-17T22:48:15.000000Z", "updated_at": "2026-12-17T22:48:15.000000Z" }
```
A program other than a browser that could use this data: a mobile app showing the queue to students, a big screen display in the classroom, a script run with `curl` + `jq`, or a Discord/Slack bot announcing who is next.

## Question 8
> **To complete in class:** the swap with my neighbour still has to be done; write here whether their project started and, if not, which step was missing from their README.

Test of my own README: I cloned my repository from GitHub into a new empty folder and followed the README step by step (`composer install`, `npm install`, `cp .env.example .env`, `php artisan key:generate`, `php artisan migrate --seed`). The project started: the `migrate` command asked *"Would you like to create it? (yes/no)"* for the missing `database/database.sqlite`, I answered yes, it created 8 tickets and 5 topics, and `/`, `/tickets`, `/tickets/create`, `/tickets/1`, `/topics/1` and `/queue.json` all answered correctly. The step people most often forget is `php artisan key:generate` (without it: *No application encryption key has been specified*), or answering *no* to the database question (with `--no-interaction`, the default is no and the database is not created).

## Bonus
- The error message now says *topic* instead of *topic id*: `$request->validate([...], [], ['topic_id' => 'topic'])`. The third argument gives custom attribute names, so the messages are `The topic field is required.` and `The selected topic is invalid.`
- The queue page shows each topic with its number of tickets, for example *Blade (1) Database (3) Git (1) Laravel (3) Setup (1)*, using `Topic::withCount('tickets')` in `index()` and `$topic->tickets_count` in the view. `withCount` adds a `COUNT(*)` subquery to the topics query, so it costs a single SQL query instead of one per topic. Each badge links to the topic page.

## Final questions

### 1. What does `Ticket::waiting()` do, and why is a scope better than repeating the `where`?
It calls the local scope `scopeWaiting()`: it adds `where status = 'waiting' order by id` to the query, so it returns the waiting tickets in queue order (`select * from "tickets" where "status" = ? order by "id" asc`). A scope gives the rule a name and writes it once: the controller (`index`, `show` for the position) and `/queue.json` all use the same definition. If the rule changes (another status, another order), only one place is changed, and the code reads like the business language (`Ticket::waiting()`) instead of SQL details. Scopes can also be chained (`Ticket::with('topic')->waiting()->where(...)`).

### 2. Which table holds the `topic_id` column, and why on that side of the relationship?
The `tickets` table. A ticket belongs to **one** topic, while a topic has **many** tickets. A column holds a single value, so the reference goes on the "many" side: each ticket row stores the id of its topic (`belongsTo`). On the topics side we would need a list of ticket ids in one column, which a relational table cannot store properly. The foreign key (`constrained()`) also guarantees that `topic_id` points to an existing topic.

### 3. Who, besides a browser, could use `/queue.json`?
Any program that speaks HTTP and reads JSON: a mobile app for the students, a JavaScript front-end (Vue/React) or a page that refreshes the queue automatically, a TV screen in the classroom, a command-line script (`curl … | jq`), a chat bot (Discord, Slack) announcing who is next, or another server that gathers statistics.
