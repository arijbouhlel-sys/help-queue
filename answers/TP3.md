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
