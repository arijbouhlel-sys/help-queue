# TP2 answers

## Question 1
No, the names are different each time (first run: Marley, Shaniya, Ayden, Alf, …; second run: Trevion, Daphney, Kavon, Sibyl, …). `migrate:fresh` deletes every table and recreates them empty, then the seeder calls the factory, and `fake()->firstName()` picks a new random name each time it is called (Faker is not seeded with a fixed value).

## Question 2
`/tickets/999` answers **404 Not Found**. The ticket was looked for by **route model binding**: the parameter `{ticket}` in the route has the same name as the parameter `Ticket $ticket` of `show()`, typed with the model, so Laravel itself runs the equivalent of `Ticket::findOrFail(999)` before calling the controller. No ticket has id 999, so it throws a `ModelNotFoundException`, turned into a 404; my `show()` method is never called.

## Question 3
I got a **404 Not Found**. Laravel checks the routes from top to bottom and uses the first one that matches. `/tickets/{ticket}` was declared before `/tickets/create`, and `{ticket}` accepts any segment, so `create` was taken as the value of `{ticket}`. Route model binding then looked for a ticket whose id is `create`, found none, and answered 404; the `create` route was never reached. After moving the `create` route above `{ticket}`, the page shows the expected error `Route [tickets.store] not defined.`

## Question 4
Without `@csrf` I got the error **419 Page Expired**. The token protects against **CSRF attacks (Cross-Site Request Forgery)**: another website could contain a hidden form that sends a POST request to my application, and the browser would add my session cookie automatically. Because that other site cannot read the secret token stored in my session, its request does not carry the right `_token` and Laravel refuses it.

## Exercise 5: validation tries
1. Empty form: `The name field is required.` and `The topic field is required.` (description is `nullable`, so no message).
2. Name filled, no topic: `The topic field is required.`
3. Option changed to `Cooking` with the developer tools: `The selected topic is invalid.` (no ticket created).

## Question 5
The name I had typed is still in the field after the refused submission. When validation fails, Laravel redirects back to the form and flashes the submitted values into the session; in the view, `value="{{ old('name') }}"` puts the old value back into the input (and `@selected(old('topic') === $topic)` / `{{ old('description') }}` do the same for the other fields).

## Question 6
Everything that runs in the browser is under the user's control: the HTML of the form can be changed with the developer tools, and a request can be sent without any form at all (curl, Postman, a script). The `<select>` only limits what an honest user sees, it guarantees nothing. Only the server is trusted, so it must check every value itself (here `Rule::in(Ticket::TOPICS)`) before saving it; otherwise invalid or malicious data reaches the database.

## Question 7
The delete form contains two hidden fields:
```html
<input type="hidden" name="_token" value="tYgo4pf1Xjt8zzjm41NO0AH5Y5AWlK0Ncahk3Rsp" autocomplete="off">
<input type="hidden" name="_method" value="DELETE">
```
- `_token`, written by `@csrf`: the CSRF token, which proves the request comes from a form of my own application (without it: 419).
- `_method`, written by `@method('DELETE')`: HTML forms can only send GET or POST. The form is sent as POST, and Laravel reads `_method` to treat the request as a DELETE, so it matches the route `Route::delete('/tickets/{ticket}', ...)` (method spoofing).

## Exercise 7: route lists

Before (five separate routes):
```
GET|HEAD  tickets ............ tickets.index   › TicketController@index
POST      tickets ............ tickets.store   › TicketController@store
GET|HEAD  tickets/create ..... tickets.create  › TicketController@create
GET|HEAD  tickets/{ticket} ... tickets.show    › TicketController@show
DELETE    tickets/{ticket} ... tickets.destroy › TicketController@destroy

Showing [5] routes
```

After (`Route::resource(...)->only([...])`):
```
GET|HEAD  tickets ............ tickets.index   › TicketController@index
POST      tickets ............ tickets.store   › TicketController@store
GET|HEAD  tickets/create ..... tickets.create  › TicketController@create
GET|HEAD  tickets/{ticket} ... tickets.show    › TicketController@show
DELETE    tickets/{ticket} ... tickets.destroy › TicketController@destroy

Showing [5] routes
```

## Question 8
Nothing changed: the same 5 routes, with the same methods, URLs, names and controller methods. Only `routes/web.php` is shorter. `Route::resource` works without any other change because my controller already follows Laravel's conventions: the methods are called `index`, `create`, `store`, `show` and `destroy`, the routes were named `tickets.index`, `tickets.show`, …, and the parameter is `{ticket}` (singular of `tickets`), which matches `Ticket $ticket` for model binding. The resource also puts `tickets/create` before `tickets/{ticket}` by itself.

## Bonus
`/tickets?topic=Git` shows only the Git tickets. In `index(Request $request)`, `$request->query('topic')` reads the value and `->when($topic, fn ($query) => $query->where('topic', $topic))` adds the `where` only when a topic is given. One link per topic (plus *All*) is shown above the list, built with `route('tickets.index', ['topic' => $topic])`; the current one is highlighted with `@class`.

## Final questions

### 1. Why did `/tickets/create` answer 404 before its route was moved?
Routes are checked from top to bottom and the first match wins. `/tickets/{ticket}` was above `/tickets/create` and `{ticket}` matches any segment, so `create` was taken as a ticket id. Model binding found no ticket with that id and answered 404 before the `create` route could be reached.

### 2. What does `@csrf` protect against, and which error do you get without it?
It protects against CSRF (Cross-Site Request Forgery): a malicious site making the visitor's browser send a request (POST, DELETE…) to my application using their session cookie. `@csrf` adds a hidden `_token` field with a secret tied to the session, that the other site cannot know. Without it Laravel answers **419 Page Expired**.

### 3. Why must validation run on the server, even when the form already limits the choices?
Because the client cannot be trusted: the HTML can be modified with the developer tools (I submitted `Cooking`) and requests can be sent with curl or a script without any form. Restrictions in the form are only for user comfort; the server is the only place where the rules can actually be enforced before data is saved.
