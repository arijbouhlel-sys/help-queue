# TP3 answers

## Question 1
The request is refused by `Rule::in(Ticket::STATUSES)`: Laravel redirects back to the ticket page and the status is **not** changed. The validation message is **`The selected status is invalid.`**
With the sheet's view exactly as given, this message is not visible, because `show.blade.php` has no `@error` block: the page just reloads with the same status. I added `@error('status') <br><small class="error">{{ $message }}</small> @enderror` inside the status form so the message is now displayed.
