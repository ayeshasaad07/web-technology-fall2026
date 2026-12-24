# Lab 12 — Part D answers

## One-word answers

Write ONE word after each colon, from the choices in brackets. Don't change anything else on the line.

- W1 What does `Book.findById` give back when no book has that id (null / undefined / false): null
- W2 In MongoDB, one record that looks like a JavaScript object is called a (document / collection / field): document
- W3 A function that uses `await` must be marked with which word (async / await / try): async
- W4 The model is named "Book". In which collection does Mongoose store it (Book / books / book): books

## Explain it

Write at least 2 full sentences under each "Your answer:" line, in your own
words. Don't delete or change the question lines.

## Q1. Why does the connection string live in `.env` and not in `app.js`? What must you do if it was ever pushed to GitHub?

Your answer:
The connection string has my database password in it, so it must stay secret in the .env file which Git does not upload. If it was ever pushed to GitHub, I must change the database password at once because just deleting the file does not make it secret again.

## Q2. The given `GET /books` route had no `await` before `Book.find()`. What did the variable `books` hold instead of the list, and what did the client get?

Your answer:
 Without await, the variable books held a Promise instead of the real list of books from the database. Because of that the route failed and the client got a 500 error with "Something went wrong" instead of the books.
