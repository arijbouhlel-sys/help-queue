# TP2 answers

## Question 1
No, the names are different each time (first run: Marley, Shaniya, Ayden, Alf, …; second run: Trevion, Daphney, Kavon, Sibyl, …). `migrate:fresh` deletes every table and recreates them empty, then the seeder calls the factory, and `fake()->firstName()` picks a new random name each time it is called (Faker is not seeded with a fixed value).

## Question 2
`/tickets/999` answers **404 Not Found**. The ticket was looked for by **route model binding**: the parameter `{ticket}` in the route has the same name as the parameter `Ticket $ticket` of `show()`, typed with the model, so Laravel itself runs the equivalent of `Ticket::findOrFail(999)` before calling the controller. No ticket has id 999, so it throws a `ModelNotFoundException`, turned into a 404; my `show()` method is never called.

## Question 3
I got a **404 Not Found**. Laravel checks the routes from top to bottom and uses the first one that matches. `/tickets/{ticket}` was declared before `/tickets/create`, and `{ticket}` accepts any segment, so `create` was taken as the value of `{ticket}`. Route model binding then looked for a ticket whose id is `create`, found none, and answered 404; the `create` route was never reached. After moving the `create` route above `{ticket}`, the page shows the expected error `Route [tickets.store] not defined.`

## Question 4
Without `@csrf` I got the error **419 Page Expired**. The token protects against **CSRF attacks (Cross-Site Request Forgery)**: another website could contain a hidden form that sends a POST request to my application, and the browser would add my session cookie automatically. Because that other site cannot read the secret token stored in my session, its request does not carry the right `_token` and Laravel refuses it.
