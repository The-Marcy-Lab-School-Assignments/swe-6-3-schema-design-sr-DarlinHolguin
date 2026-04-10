# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
At first look this data table violates the normalization rule of Atomicity. When looking at the `genres` column I realized that on every row in this table had a comma, meaning it had more than one value for every cell. Doing this causes the table to be harder to work with making updates harder and making you put it more effort to update as well, which can turn into data corruption or a bug if you don't update everything. I would fix this by creating a separate `genres` table and a `book_genres` table to connect every book each book to its genres so that every cell holds its own value.

I also noticed that this table has **repeated data**. Maya patel's name, email, shows up 2 times in this table, and same with the books, both 201 and 202 `book_id` along with their `book_title`,`author_name` and `genre`, which all show up 2 times across the table. If Maya changed her email you would have to update every row that she appears in and if you were to miss one then you will end up with **inconsistent data**. I would fix this by making patrons into their own table and books into their own table, then just referencing them by id in a checkouts table.

Finally I came to the conclusion that authors could also have their own table considering that an author could have published many books so that data can also be repetitive.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**
A one-to-many relationship is between two tables where theres an instance and can be referenced by many other rows from any other table. You can picture this in a way how a mother can have many biological kids but a kid can only have 1 biological mother. In a relational database you would represent this by putting a foreign key which is a column in a table that references the primary key of another table, so in the `sons` table having a `mother_id` column that references a `mothers` table.

A many-to-many relationship is where rows in each table can reference many rows in the other. A real world example of this would be a player and games, a player can own many games, but a game can also have many players. This cannot be represented with a foreign key because then it would only allow for one value from each table, like we mentioned players -> games, and games -> players. So instead you need an **association/bridge table** that sits between them, like a `player_games` table that has a `player_id` and a `game_id` on every row, where each row represents one player owning one game.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**
Referential integrity is when the database guarantees that every foreign key value in a table actually points to a real row in the table it references. PostgreSQL enforces this by rejecting any insert where that value doesn't exist in the referenced table.

This enforcement determines the order in which you must create and drop tables because Postgres needs to determine if the column its linking to is actually there. For example when creating tables you make a table called `players` and this table references another table you create thats called `games` then you need to create the table that is being dependent first. If your dropping tables then you would do these steps in reverse order, where you drop the less dependent table first. If you tried to do these in the wrong order then Postgres would throw out a foreign key constraint error.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
An association table needs a `UNIQUE(col1, col2)` constraint on its two foreign key columns because it prevents the same pair of values from appearing more than once on any rows. This prevents the problem of a table linking columns to the same rows twice. For example in a `player_games` table you don't want the same player linked to the same game twice, so the pair of `player_id` and `game_id` has to be unique.

Making each column individually `UNIQUE` wouldn't solve it because then it would make it so each player could only own one game and each game could only have one player. This is why the constraint needs to be only on the same pair values, so that a player can own many games and a game can have many players but the same player cannot be linked to the same game more than once.
