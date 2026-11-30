# Savepoint: slide script and study guide

La'Damian Cunningham

Use these notes with the seven-slide presentation. Practice the ideas, then speak in your own words. Allow about five minutes, including the demo.

## Slide 1: Introduction

About 25 seconds.

SAY: “My project is called Savepoint. It is a management system for a video game store. Staff can manage the game catalogue, publishers, genres and customers, and create orders. The project uses a MySQL relational database, a Flask backend written in Python, and a browser interface.”

UNDERSTAND: Staff-facing means the person using it is managing the store. It is not a customer checkout website.

Source: README, app.py and schema.sql.

## Slide 2: How the application works

About 35 seconds.

SAY: “The application has three main parts. The frontend is the page the user sees. JavaScript sends requests to the Flask API. Flask checks those requests and runs SQL against MySQL. The database sends the results back, and the page displays them. For example, when I save a game, that information travels through the API before it becomes a database record.”

UNDERSTAND: An API is the set of requests the frontend can make to the backend. JSON is the format used to send the data. SQL is the language used to read and change database records.

Source: static/app.js, routes/games.py, db.py.

## Slide 3: Database relationships

About 45 seconds.

SAY: “The database has seven tables. A publisher can have many games, and a customer can have many orders. A game can have several genres, so game_genres connects games and genres. The order_items table connects each order to the games being purchased. It also stores the quantity and price at the time of purchase. A view called order_totals calculates each order’s total.”

UNDERSTAND: A primary key identifies a row, such as game_id. A foreign key points to a related row, such as publisher_id in games. A junction table stores links in a many-to-many relationship. The seven tables are publishers, genres, games, game_genres, customers, orders and order_items.

Source: database/schema.sql.

## Slide 4: CRUD

About 30 seconds.

SAY: “CRUD stands for create, read, update and delete. In the catalogue, adding a game is create, displaying or searching games is read, editing a price is update, and removing a permitted game is delete. The API uses POST, GET, PUT and DELETE for these actions. Some deletions are blocked because other records depend on that information.”

UNDERSTAND: Deleting a game already used in an order would break the order history. A foreign key prevents that. You can demonstrate all four operations safely using a new, unused genre.

Source: routes/games.py and database/schema.sql.

## Slide 5: Orders and stock

About 45 seconds.

SAY: “Orders need several database changes to succeed together. The application creates the order, saves its items and subtracts stock inside a transaction. If any item is unavailable, it rolls back the entire order. For example, if a game starts with eight copies and I order two, six remain. Cancelling that pending order restores the two copies. The application also locks the game rows while checking stock so competing orders cannot both buy the same last copy.”

UNDERSTAND: A transaction means all the related changes happen, or none happen. A rollback undoes that transaction’s changes. A pending order may be completed or cancelled; completed and cancelled orders cannot change status again. Saving unit_price preserves the original price even if the catalogue price changes later.

Source: routes/orders.py and db.py.

## Slide 6: Validation and limits

About 25 seconds.

SAY: “The project passed twelve API tests in a separate test database. These checks cover CRUD operations, invalid input, duplicates, foreign keys and order behaviour. The database also rejects negative stock and duplicate customer emails. This is a local classroom application. User login, online payments and production hosting would be future improvements.”

UNDERSTAND: API tests send requests and check the returned results and database behaviour. They do not prove that every possible bug is absent. Do not run the tests on records you want to keep because they reset the sample database.

Source: tests/test_api.py and verified test run from the project update.

## Slide 7: Live demonstration

About 90 seconds.

SAY WHILE DEMONSTRATING: “First, I’ll add a temporary genre called Class Demo. Now I can see it in the list, edit its name and delete it. That demonstrates CRUD. Next, I’ll note this game’s stock and place an order for one copy. The stock decreases by one. I can open the order details, cancel the pending order, and check that the stock returns to the original amount. This shows that the interface, API and database work together.”

ACTIONS: Genres > add Class Demo > rename Class Demo Updated > delete that unused entry. Games > choose an in-stock game and note stock. New order > sample customer > chosen game > quantity 1 > place. Orders > open the new order’s details > cancel pending order > return to Games and verify stock.

IF SOMETHING FAILS: Describe the error you see. Use the screenshots to explain the intended workflow rather than claiming it succeeded.

Source: running application and routes/orders.py.

## Quick understanding check

1. What happens between pressing Save and seeing the new game?
2. Why does game_genres need both a game ID and a genre ID?
3. If the second item in an order has no stock, what should happen to the first item?
4. Why keep a purchase-time price in order_items?
5. Why can cancelling an order only restore stock once?

Answers: the browser sends JSON to Flask, Flask validates and writes to MySQL, then the browser refreshes; the IDs identify the association; roll back the whole order; protect historical prices; only pending orders can be cancelled.

