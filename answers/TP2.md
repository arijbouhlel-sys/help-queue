# TP2 answers

## Question 1
No, the names are different each time (first run: Marley, Shaniya, Ayden, Alf, …; second run: Trevion, Daphney, Kavon, Sibyl, …). `migrate:fresh` deletes every table and recreates them empty, then the seeder calls the factory, and `fake()->firstName()` picks a new random name each time it is called (Faker is not seeded with a fixed value).
