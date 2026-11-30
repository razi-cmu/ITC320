# Week 14: Security Best Practices

Every page you have built this term runs in someone else's browser. This week covers the most common ways client-side code is attacked and the habits that prevent them: displaying data safely, not trusting outside data, keeping secrets off the page, and locking down how the page loads its files. The exercises secure the Northside Book Club page before you check your own term project.

## The Browser Belongs to the User

Your server sends HTML, CSS and JavaScript to the browser, and from then on the user controls all of it. Anyone can:

- Read every file in DevTools (Sources panel) or with View Page Source.
- Change any variable or call any function in the Console.
- Edit `localStorage` in the Application panel.
- Send requests to your server without using your page at all.

Week 13 showed the first lesson of this: client-side validation is for the user's convenience, and the server must check every value again. This week adds three more:

1. Never let outside data run as code (cross-site scripting).
2. Never put secrets in client code or browser storage.
3. Control where your page's files come from, and keep those files up to date.

## Demo Files Setup

Every theory example in this lecture runs on one demo page: a comment box for the book club. Create a folder named `security-demo` with the two files below, and open `index.html` with Live Server.

Given: `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Security Demo</title>
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
    integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB"
    crossorigin="anonymous">
</head>
<body>
  <main class="container py-4">
    <h1 class="h3 mb-3">Northside Book Club Comments</h1>

    <p id="welcome" class="lead"></p>

    <div class="mb-3">
      <label for="comment" class="form-label">Comment</label>
      <input type="text" id="comment" class="form-control" maxlength="200">
    </div>

    <div class="d-flex gap-2 mb-3">
      <button type="button" id="post-unsafe" class="btn btn-outline-danger">Post Unsafely</button>
      <button type="button" id="post-safe" class="btn btn-primary">Post Safely</button>
      <button type="button" id="admin" class="btn btn-outline-secondary ms-auto">Admin</button>
    </div>

    <p id="output" class="border rounded p-3"></p>
  </main>

  <script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>
  <script src="demo.js"></script>
</body>
</html>
```

Given: `demo.js`

```javascript
// demo.js

$(function () {

});
```

Checkpoint: The page shows a Comment box, three buttons (Post Unsafely, Post Safely and Admin), and an empty output box under them. The buttons do nothing yet.

## Cross-Site Scripting (XSS)

Many pages show what the user typed: a preview, a greeting, a search term. Add this inside the ready function. It shows the comment in the output box with `.html()`:

```javascript
  $("#post-unsafe").on("click", () => {
    const text = $("#comment").val();

    $("#output").html(text);
  });
```

Type "Great book!" and click Post Unsafely: it works. Now try each of these:

| Comment | What happens |
| --- | --- |
| `<b>Great</b> book!` | "Great" is bold: the browser read the tags as HTML, not text |
| `<h1>LOUD</h1>` | A huge heading appears in the output box |
| `<div style="position:fixed;inset:0;background:black"></div>` | The whole page turns black. Reload to get it back |
| `<img src="x" onerror="alert('Hacked')">` | An alert pops up: the image fails to load, so its `onerror` code runs |
| `<script>alert('Hacked')</script>` | An alert pops up: jQuery's `.html()` runs `<script>` tags |

This is cross-site scripting (XSS): text from a user ends up on the page as HTML. The browser cannot tell your HTML from the user's, so any code in the text runs with full access to the page. On a real site, comments are saved and shown to every visitor, so one bad comment runs in everyone's browser.

The alert is only a demo. Run this in the Console, then post `<img src="x" onerror="alert(localStorage.getItem('nbc-token'))">` with Post Unsafely:

```javascript
localStorage.setItem("nbc-token", "abc123");
```

The alert shows `abc123`. Instead of an alert, an attacker's code could send that value to another site.

Now add the safe version inside the ready function. The only change is `.text()` instead of `.html()`:

```javascript
  $("#post-safe").on("click", () => {
    const text = $("#comment").val();

    $("#output").text(text);
  });
```

Post the same comments with Post Safely. Each one appears exactly as typed, tags included, and nothing runs. `.text()` always sets text, never HTML.

Checkpoint: Post Unsafely makes bold text, a heading, a black page and two alerts. Post Safely shows all five comments as plain text.

## Building Pages Safely

The rule is always the same: put outside data on the page as text, never as HTML.

| Unsafe with outside data | Safe |
| --- | --- |
| `element.innerHTML = text` | `element.textContent = text` (Week 4) |
| `$(el).html(text)` | `$(el).text(text)` |
| `` $(el).append(`<li>${text}</li>`) `` | `$("<li>").text(text).appendTo(el)` |
| `` $("#list").html(`<h3>${book.title}</h3>`) `` | `$("<h3>").text(book.title)` (Week 11) |

Points to notice:

- A template literal does not make HTML safe. `${text}` inserts the text exactly as typed, tags included.
- `innerHTML` will not run a `<script>` tag, but jQuery's `.html()` and `.append()` do. All of them are unsafe with outside data, because of `onerror`.
- `.html()` is fine for HTML you wrote yourself with no outside data in it.
- Links need one more check. `$("<a>").attr("href", url)` is safe for text, but a URL such as `javascript:alert('Hacked')` runs code when clicked. Only use a URL from outside data if it starts with `https://` (Exercise 1 Challenge).

## Treat Outside Data as Untrusted

Form fields are not the only outside data. Treat all of these the same way:

| Source | Week | Example |
| --- | --- | --- |
| Form fields | 11, 13 | A comment or a book title |
| URL parameters | 9 | `index.html?name=Maya` |
| Web Storage | 9 | A saved list read with `JSON.parse()` |
| Web APIs | 10, 11 | Book titles from Open Library |

URL parameters are easy to forget, because they look like part of your own page. Add this inside the ready function:

```javascript
  const params = new URLSearchParams(location.search);
  const visitor = params.get("name");

  if (visitor) {
    $("#welcome").text(`Welcome back, ${visitor}!`);
  }
```

Open `index.html?name=Maya`: the page says "Welcome back, Maya!". Now open:

```text
index.html?name=<img src=x onerror=alert('Hacked')>
```

The tags appear as text. Change `.text(` to `.html(` and reload: the alert runs. An attacker only needs to get a victim to click a link like this one. Change it back to `.text(`.

Saved data needs one more check. Anyone can edit `localStorage` in the Application panel, so a saved value may not be valid JSON, may not be an array, or may hold objects with missing fields. When loading, use the Week 10 guards (`null` check, `try...catch` around `JSON.parse()`, `Array.isArray()`) and then check each item before using it. Exercise 1 Step 3 does this.

Checkpoint: `?name=Maya` shows the welcome. The `img` link shows the tags as text with `.text()` and an alert with `.html()`.

## What Never to Store in Web Storage

Week 9 introduced `localStorage` and `sessionStorage`. They are handy, but they are not a safe:

- Any script on the page can read them, including every library you load from a CDN and any code injected through XSS (the `nbc-token` demo above).
- Anyone using the computer can read them in the Application panel.
- They are not encrypted and do not expire unless your code removes them.

| Fine to store | Never store |
| --- | --- |
| Theme or language choice | Passwords |
| Votes, filters, a draft comment | Credit card or bank numbers |
| Items in a reading list | API keys or login tokens |
| | Personal details such as a student ID or home address |

Also remember that storage belongs to one browser on one computer. Data saved there is never shared with other users, so it cannot hold anything the whole club should see, such as an official reading list.

## No Secrets in Client Code

Anything in your JavaScript is public. Student projects often contain an API key or an admin password, so try being the attacker. Add these lines at the top of `demo.js`, above the ready function:

```javascript
const API_KEY = "MY_SECRET_KEY_123";
const ADMIN_PASSWORD = "letmein";

function showAdminTools() {
  $("#output").text("Admin tools unlocked.");
}
```

Then add the Admin button's listener inside the ready function:

```javascript
  $("#admin").on("click", () => {
    if (prompt("Admin password:") === ADMIN_PASSWORD) {
      showAdminTools();
    } else {
      $("#output").text("Wrong password.");
    }
  });
```

Click Admin and type `letmein`: the output box says "Admin tools unlocked." Any other password shows "Wrong password."

Now open the Console and type each line:

| Type in the Console | Result |
| --- | --- |
| `API_KEY` | `"MY_SECRET_KEY_123"` |
| `ADMIN_PASSWORD` | `"letmein"` |
| `showAdminTools()` | "Admin tools unlocked." appears, with no password at all |

Variables and functions declared outside every function are global, so the Console can use them by name. Nobody needs to guess the password: they can read it or skip the check.

Checkpoint: Each Console line gives the result in the table.

## Hiding Code Is Not Protection

A common first fix is to move the secrets inside the ready function. Cut the `API_KEY`, `ADMIN_PASSWORD` and `showAdminTools()` lines from the top of the file and paste them at the start of the ready function, indented. Reload and type `API_KEY` in the Console: `ReferenceError: API_KEY is not defined`.

It looks safe, but it is not:

1. Open the Sources panel and click `demo.js`. Both values are in plain sight. The browser needs the code to run it, so the user can always read it.
2. Set a breakpoint (Week 5) by clicking the line number of the `if (prompt(...))` line, then click Admin. While the page is paused, type `ADMIN_PASSWORD` in the Console: it shows `"letmein"`. You could also type `showAdminTools()` here. Click Resume (or press F8) to continue.

While paused, the Console only sees variables that the paused code uses, so `API_KEY` still says "not defined" there. It is still readable in the Sources panel.

Keeping code inside the ready function is a good habit, because it stops name clashes and casual tampering. It is not security.

Checkpoint: With the secrets inside the ready function, `API_KEY` in the Console gives a `ReferenceError`, but the Sources panel shows both values, and the breakpoint shows `"letmein"`.

## Where Secrets Belong

The only real protection is to keep secrets and checks out of the browser:

| Task | In the browser (your JavaScript) | On a server |
| --- | --- | --- |
| Admin password | Asks for it and sends it over HTTPS | Stores it safely, checks it, and only then sends admin data |
| Admin actions | Shows the admin buttons | Checks on every request that the user really is an admin |
| Paid or private API key | Asks your server for the data | Keeps the key and calls the API |

- If a check runs in the browser, the user can read it, change it or skip it. Hiding the password with a hash does not help, because the attacker simply calls `showAdminTools()`.
- Minifying or splitting code into other files does not help either.
- A public GitHub repository (Week 7) is public too. If you commit a real key by mistake, deleting the commit is not enough: revoke the key and make a new one.
- Some keys are designed to be public, such as a maps key that only works on your domain. The service's documentation says so.
- This course does not build servers. In your term project, leave out passwords, private keys and admin checks rather than putting them in client code.

## Exercise 1: Secure the Book Club Page

A new club volunteer changed the Week 13 Book Club page. Suggestions are now saved in `localStorage`, there is an admin button to clear them, and some code was rewritten with `.html()`. In this exercise, you find and fix the security problems those changes added.

Create a folder named `bookclub-secure` with the three files below. They are complete, so you do not need your Week 13 files.

Given: `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Northside Book Club</title>
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
    integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB"
    crossorigin="anonymous">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <nav class="navbar bg-primary" data-bs-theme="dark">
    <div class="container">
      <span class="navbar-brand">Northside Book Club</span>
    </div>
  </nav>

  <main class="container py-4">
    <p class="text-body-secondary">This season's reading list</p>

    <div id="genre-buttons" class="d-flex flex-wrap gap-2 mb-3"></div>

    <p id="message" class="alert alert-success"></p>

    <div id="book-list" class="row g-3"></div>

    <section id="votes" class="mt-4">
      <h2 class="h4">Votes</h2>
      <div id="vote-list" class="d-flex flex-wrap gap-2"></div>
    </section>

    <section id="suggest" class="card mt-4">
      <div class="card-body">
        <h2 class="h4">Suggest a Book</h2>

        <form id="suggest-form" class="row g-3" novalidate>
          <div class="col-md-6">
            <label for="title" class="form-label">Title</label>
            <input type="text" id="title" class="form-control" required maxlength="60">
            <div id="title-feedback" class="invalid-feedback">Enter the book's title.</div>
          </div>

          <div class="col-md-6">
            <label for="author" class="form-label">Author</label>
            <input type="text" id="author" class="form-control" required maxlength="40">
            <div class="invalid-feedback">Enter the author's name.</div>
          </div>

          <div class="col-md-6">
            <label for="genre" class="form-label">Genre</label>
            <select id="genre" class="form-select" required>
              <option value="">Choose...</option>
              <option>Mystery</option>
              <option>Fantasy</option>
              <option>Nonfiction</option>
              <option>Poetry</option>
            </select>
            <div class="invalid-feedback">Choose a genre.</div>
          </div>

          <div class="col-md-6">
            <label for="pages" class="form-label">Pages</label>
            <input type="number" id="pages" class="form-control" required min="50" max="1500">
            <div class="invalid-feedback">Enter a whole number from 50 to 1500.</div>
          </div>

          <div class="col-12 d-flex gap-2">
            <button type="submit" class="btn btn-primary">Suggest Book</button>
            <button type="button" id="clear-suggestions" class="btn btn-outline-danger">Clear Suggestions (Admin)</button>
          </div>
        </form>
      </div>
    </section>
  </main>

  <footer class="container pb-4">
    <button type="button" class="btn btn-link p-0" onclick="window.scrollTo(0, 0)">Back to top</button>
  </footer>

  <script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>
  <script src="books.js"></script>
</body>
</html>
```

Given: `styles.css`

```css
#message {
  display: none;
}
```

Given: `books.js`

```javascript
// books.js

$(function () {
  $.fx.off = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  const SUGGESTIONS_KEY = "nbc-suggestions";
  const ADMIN_PASSWORD = "nbc-admin-2026";

  const books = [
    { title: "The Silent Orchard", author: "Lena Hart", genre: "Mystery", pages: 312 },
    { title: "Paper Moons", author: "Omar Reyes", genre: "Fantasy", pages: 458 },
    { title: "Field Notes", author: "Priya Nand", genre: "Nonfiction", pages: 224 },
    { title: "The Last Ferry", author: "Sam Okafor", genre: "Mystery", pages: 276 },
    { title: "Glass Harbor", author: "Ines Duarte", genre: "Fantasy", pages: 390 },
    { title: "Small Habits", author: "Theo Lund", genre: "Nonfiction", pages: 198 }
  ];

  const suggestions = JSON.parse(localStorage.getItem(SUGGESTIONS_KEY)) || [];
  suggestions.forEach((book) => books.push(book));

  const votes = new Map();

  function renderBooks(list) {
    $("#book-list").empty().show();

    list.forEach((book, index) => {
      const details = $("<p>")
        .addClass("details small mb-2")
        .text(`${book.genre} | ${book.pages} pages`)
        .hide();

      const card = $("<div>").addClass("card h-100 border-start border-4 border-warning");

      const detailsButton = $("<button>")
        .attr("type", "button")
        .addClass("btn btn-outline-secondary btn-sm")
        .text("Details")
        .on("click", () => details.slideToggle("fast"));

      const voteButton = $("<button>")
        .attr("type", "button")
        .addClass("btn btn-primary btn-sm")
        .text("Vote")
        .on("click", () => {
          addVote(book.title);
          nudge(card);
        });

      const body = $("<div>").addClass("card-body").html(`
        <h3 class="card-title h5">${book.title}</h3>
        <p class="card-text text-body-secondary mb-1">${book.author}</p>
      `);

      body.append(details, $("<div>").addClass("d-flex gap-2").append(detailsButton, voteButton));

      $("<div>")
        .addClass("col-md-6 col-lg-4")
        .append(card.append(body))
        .hide()
        .appendTo("#book-list")
        .delay(index * 100)
        .fadeIn();
    });
  }

  function addGenreButton(label) {
    $("<button>")
      .attr("type", "button")
      .addClass("btn btn-outline-primary btn-sm")
      .text(label)
      .on("click", () => {
        $("#book-list").stop(true, true).fadeOut("fast", () => {
          if (label === "All") {
            renderBooks(books);
          } else {
            renderBooks(books.filter((book) => book.genre === label));
          }
        });
      })
      .appendTo("#genre-buttons");
  }

  function addVote(title) {
    if (votes.has(title)) {
      votes.set(title, votes.get(title) + 1);
    } else {
      votes.set(title, 1);
    }

    showVotes();
    showMessage(`Vote counted for <strong>${title}</strong>.`);
  }

  function showVotes() {
    $("#vote-list").empty();

    votes.forEach((count, title) => {
      $("#vote-list").append(`<span class="badge rounded-pill text-bg-primary">${title}: ${count}</span>`);
    });
  }

  function showMessage(text) {
    $("#message")
      .html(text)
      .stop(true, true)
      .fadeIn()
      .delay(1500)
      .fadeOut();
  }

  function nudge(card) {
    card.stop(true, true)
      .animate({ marginLeft: "8px" }, 150)
      .animate({ marginLeft: "0px" }, 150);
  }

  function addSuggestion() {
    const book = {
      title: $("#title").val(),
      author: $("#author").val(),
      genre: $("#genre").val(),
      pages: Number($("#pages").val())
    };

    books.push(book);
    suggestions.push(book);
    localStorage.setItem(SUGGESTIONS_KEY, JSON.stringify(suggestions));

    if (!genres.has(book.genre)) {
      genres.add(book.genre);
      addGenreButton(book.genre);
    }

    renderBooks(books);
    showMessage(`Thank you! <strong>${book.title}</strong> was added to the list.`);
  }

  function checkTitle() {
    const titleInput = $("#title")[0];
    const title = $("#title").val().trim().toLowerCase();
    const found = books.find((book) => book.title.toLowerCase() === title);

    if (found) {
      titleInput.setCustomValidity("This book is already on the list.");
      $("#title-feedback").text("This book is already on the reading list.");
    } else {
      titleInput.setCustomValidity("");
      $("#title-feedback").text("Enter the book's title.");
    }
  }

  $("#title").on("input", checkTitle);

  $("#suggest-form").on("submit", function (event) {
    event.preventDefault();

    $("#title, #author").each(function () {
      $(this).val($(this).val().trim());
    });

    checkTitle();

    if (!this.checkValidity()) {
      $(this).addClass("was-validated");
      $(this).find(":invalid").first().trigger("focus");
      return;
    }

    addSuggestion();
    this.reset();
    $(this).removeClass("was-validated");
  });

  $("#clear-suggestions").on("click", () => {
    if (prompt("Admin password:") !== ADMIN_PASSWORD) {
      showMessage("Wrong password.");
      return;
    }

    localStorage.removeItem(SUGGESTIONS_KEY);
    location.reload();
  });

  const genres = new Set(books.map((book) => book.genre));

  addGenreButton("All");
  genres.forEach((genre) => addGenreButton(genre));

  renderBooks(books);
});
```

Checkpoint: Open the page with Live Server. Six book cards fade in, voting shows a message with the title in bold, and Suggest a Book works as in Week 13.

### Step 1: Fix the Book Cards

Suggest a book with this title, any author, Poetry, and 120 pages:

```text
<img src=x onerror=alert('Hacked')>
```

Two alerts pop up. Reload the page: the alert runs again, because the title was saved in `localStorage`. This is stored XSS: the attack runs for everyone who loads the saved data.

In `renderBooks()`, the card body is built with `.html()` and a template literal. Replace the `const body = ...` statement and the `body.append(...)` line below it with:

```javascript
      const body = $("<div>").addClass("card-body").append(
        $("<h3>").addClass("card-title h5").text(book.title),
        $("<p>").addClass("card-text text-body-secondary mb-1").text(book.author),
        details,
        $("<div>").addClass("d-flex gap-2").append(detailsButton, voteButton)
      );
```

Checkpoint: Reload. The card shows the title as plain text, with no alert from the card. One alert still appears when you suggest the book, because the message is still unsafe.

### Step 2: Fix the Message and the Votes

`showMessage()` and `showVotes()` have the same problem. In `showMessage()`, change `.html(text)` to `.text(text)`. Then remove `<strong>` and `</strong>` from the two messages in `addVote()` and `addSuggestion()`, because they would now appear as text:

```javascript
showMessage(`Vote counted for ${title}.`);
```

```javascript
showMessage(`Thank you! ${book.title} was added to the list.`);
```

In `showVotes()`, replace the `append()` line inside the `forEach()` with the Week 12 version:

```javascript
      $("<span>")
        .addClass("badge rounded-pill text-bg-primary")
        .text(`${title}: ${count}`)
        .appendTo("#vote-list");
```

Checkpoint: Vote for the `img` book. The message and the vote badge show the tags as text, and no alert appears anywhere. Suggest another book with the same kind of title: still no alert.

### Step 3: Check Saved Suggestions When Loading

The page reads `localStorage` with no checks. In the Console, run:

```javascript
localStorage.setItem("nbc-suggestions", "not json");
```

Reload. The book list is empty and the Console shows a `SyntaxError`: one bad value breaks the whole page.

Replace the line `const suggestions = JSON.parse(...) || [];` with:

```javascript
  const suggestions = loadSuggestions();
```

Then add these two functions before `addSuggestion()`:

```javascript
  function isValidBook(book) {
    return typeof book === "object" && book !== null &&
      typeof book.title === "string" && book.title.trim() !== "" &&
      typeof book.author === "string" && book.author.trim() !== "" &&
      typeof book.genre === "string" && book.genre !== "" &&
      typeof book.pages === "number";
  }

  function loadSuggestions() {
    const saved = localStorage.getItem(SUGGESTIONS_KEY);

    if (saved === null) {
      return [];
    }

    try {
      const data = JSON.parse(saved);

      if (!Array.isArray(data)) {
        return [];
      }

      return data.filter(isValidBook);
    } catch (error) {
      console.warn("Saved suggestions were not valid JSON.");
      return [];
    }
  }
```

- `loadSuggestions()` uses the Week 10 guards, so bad JSON or a value that is not an array gives an empty list.
- `filter(isValidBook)` keeps only items with the right fields and types. Saved data did not go through the form, so the form's rules never checked it.
- `typeof null` is `"object"` in JavaScript, which is why `isValidBook()` checks `book !== null` too.
- Both are function declarations, so they can be called above the place where they are written.

Checkpoint: Reload with `"not json"` saved: the six books appear and the Console shows a warning instead of an error. Then run `localStorage.setItem("nbc-suggestions", '[{"title": 5}]')` and reload: the bad item is skipped.

### Step 4: Remove the Fake Admin Password

Click Clear Suggestions (Admin). The password prompt looks secure, but the password is on line 7 of `books.js`, and anyone could run `localStorage.removeItem("nbc-suggestions")` in the Console anyway. There is nothing to protect either: suggestions live in this browser only, so the button can only ever clear the user's own suggestions.

Delete the `ADMIN_PASSWORD` constant. Replace the `if` statement in the `#clear-suggestions` listener with a `confirm()` (Week 9):

```javascript
    if (!confirm("Remove the books you suggested in this browser?")) {
      return;
    }
```

In `index.html`, change the button text to `Clear My Suggestions`.

Checkpoint: Clicking Clear My Suggestions asks for confirmation. OK reloads the page with only the six original books. Cancel changes nothing.

### Solution

`index.html` changes only the button text in Step 4:

```html
            <button type="button" id="clear-suggestions" class="btn btn-outline-danger">Clear My Suggestions</button>
```

```javascript
// books.js

$(function () {
  $.fx.off = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  const SUGGESTIONS_KEY = "nbc-suggestions";

  const books = [
    { title: "The Silent Orchard", author: "Lena Hart", genre: "Mystery", pages: 312 },
    { title: "Paper Moons", author: "Omar Reyes", genre: "Fantasy", pages: 458 },
    { title: "Field Notes", author: "Priya Nand", genre: "Nonfiction", pages: 224 },
    { title: "The Last Ferry", author: "Sam Okafor", genre: "Mystery", pages: 276 },
    { title: "Glass Harbor", author: "Ines Duarte", genre: "Fantasy", pages: 390 },
    { title: "Small Habits", author: "Theo Lund", genre: "Nonfiction", pages: 198 }
  ];

  const suggestions = loadSuggestions();
  suggestions.forEach((book) => books.push(book));

  const votes = new Map();

  function renderBooks(list) {
    $("#book-list").empty().show();

    list.forEach((book, index) => {
      const details = $("<p>")
        .addClass("details small mb-2")
        .text(`${book.genre} | ${book.pages} pages`)
        .hide();

      const card = $("<div>").addClass("card h-100 border-start border-4 border-warning");

      const detailsButton = $("<button>")
        .attr("type", "button")
        .addClass("btn btn-outline-secondary btn-sm")
        .text("Details")
        .on("click", () => details.slideToggle("fast"));

      const voteButton = $("<button>")
        .attr("type", "button")
        .addClass("btn btn-primary btn-sm")
        .text("Vote")
        .on("click", () => {
          addVote(book.title);
          nudge(card);
        });

      const body = $("<div>").addClass("card-body").append(
        $("<h3>").addClass("card-title h5").text(book.title),
        $("<p>").addClass("card-text text-body-secondary mb-1").text(book.author),
        details,
        $("<div>").addClass("d-flex gap-2").append(detailsButton, voteButton)
      );

      $("<div>")
        .addClass("col-md-6 col-lg-4")
        .append(card.append(body))
        .hide()
        .appendTo("#book-list")
        .delay(index * 100)
        .fadeIn();
    });
  }

  function addGenreButton(label) {
    $("<button>")
      .attr("type", "button")
      .addClass("btn btn-outline-primary btn-sm")
      .text(label)
      .on("click", () => {
        $("#book-list").stop(true, true).fadeOut("fast", () => {
          if (label === "All") {
            renderBooks(books);
          } else {
            renderBooks(books.filter((book) => book.genre === label));
          }
        });
      })
      .appendTo("#genre-buttons");
  }

  function addVote(title) {
    if (votes.has(title)) {
      votes.set(title, votes.get(title) + 1);
    } else {
      votes.set(title, 1);
    }

    showVotes();
    showMessage(`Vote counted for ${title}.`);
  }

  function showVotes() {
    $("#vote-list").empty();

    votes.forEach((count, title) => {
      $("<span>")
        .addClass("badge rounded-pill text-bg-primary")
        .text(`${title}: ${count}`)
        .appendTo("#vote-list");
    });
  }

  function showMessage(text) {
    $("#message")
      .text(text)
      .stop(true, true)
      .fadeIn()
      .delay(1500)
      .fadeOut();
  }

  function nudge(card) {
    card.stop(true, true)
      .animate({ marginLeft: "8px" }, 150)
      .animate({ marginLeft: "0px" }, 150);
  }

  function isValidBook(book) {
    return typeof book === "object" && book !== null &&
      typeof book.title === "string" && book.title.trim() !== "" &&
      typeof book.author === "string" && book.author.trim() !== "" &&
      typeof book.genre === "string" && book.genre !== "" &&
      typeof book.pages === "number";
  }

  function loadSuggestions() {
    const saved = localStorage.getItem(SUGGESTIONS_KEY);

    if (saved === null) {
      return [];
    }

    try {
      const data = JSON.parse(saved);

      if (!Array.isArray(data)) {
        return [];
      }

      return data.filter(isValidBook);
    } catch (error) {
      console.warn("Saved suggestions were not valid JSON.");
      return [];
    }
  }

  function addSuggestion() {
    const book = {
      title: $("#title").val(),
      author: $("#author").val(),
      genre: $("#genre").val(),
      pages: Number($("#pages").val())
    };

    books.push(book);
    suggestions.push(book);
    localStorage.setItem(SUGGESTIONS_KEY, JSON.stringify(suggestions));

    if (!genres.has(book.genre)) {
      genres.add(book.genre);
      addGenreButton(book.genre);
    }

    renderBooks(books);
    showMessage(`Thank you! ${book.title} was added to the list.`);
  }

  function checkTitle() {
    const titleInput = $("#title")[0];
    const title = $("#title").val().trim().toLowerCase();
    const found = books.find((book) => book.title.toLowerCase() === title);

    if (found) {
      titleInput.setCustomValidity("This book is already on the list.");
      $("#title-feedback").text("This book is already on the reading list.");
    } else {
      titleInput.setCustomValidity("");
      $("#title-feedback").text("Enter the book's title.");
    }
  }

  $("#title").on("input", checkTitle);

  $("#suggest-form").on("submit", function (event) {
    event.preventDefault();

    $("#title, #author").each(function () {
      $(this).val($(this).val().trim());
    });

    checkTitle();

    if (!this.checkValidity()) {
      $(this).addClass("was-validated");
      $(this).find(":invalid").first().trigger("focus");
      return;
    }

    addSuggestion();
    this.reset();
    $(this).removeClass("was-validated");
  });

  $("#clear-suggestions").on("click", () => {
    if (!confirm("Remove the books you suggested in this browser?")) {
      return;
    }

    localStorage.removeItem(SUGGESTIONS_KEY);
    location.reload();
  });

  const genres = new Set(books.map((book) => book.genre));

  addGenreButton("All");
  genres.forEach((genre) => addGenreButton(genre));

  renderBooks(books);
});
```

A real club site would keep suggestions on a server, check every value there again, and use a real login for admin tools. The browser-side fixes in this exercise are still needed, because the server's data is shown on the page in the same way.

**Challenge:** Add an optional "Where to find it" field for a web address. When a suggestion has an address that starts with `https://`, its Details line shows a "Find it" link. Reject any other address with the message "Use an address that starts with https://", because `type="url"` alone accepts `javascript:alert('Hacked')`.

Add this field to the form in `index.html`, just before the column holding the buttons:

```html
          <div class="col-12">
            <label for="link" class="form-label">Where to find it (optional)</label>
            <input type="url" id="link" class="form-control" placeholder="https://">
            <div class="invalid-feedback">Use an address that starts with https://</div>
          </div>
```

Add the address to the book object in `addSuggestion()`:

```javascript
      pages: Number($("#pages").val()),
      link: $("#link").val().trim()
```

Add `checkLink()` and its listener after the `#title` listener, and call `checkLink();` in the submit listener right after `checkTitle();`:

```javascript
  function checkLink() {
    const linkInput = $("#link")[0];
    const link = $("#link").val().trim();

    if (link !== "" && !link.startsWith("https://")) {
      linkInput.setCustomValidity("Use an address that starts with https://");
    } else {
      linkInput.setCustomValidity("");
    }
  }

  $("#link").on("input", checkLink);
```

Finally, in `renderBooks()`, add the link right after the `details` paragraph is created:

```javascript
      if (book.link && book.link.startsWith("https://")) {
        details.append(" | ", $("<a>").attr("href", book.link).text("Find it"));
      }
```

The address is checked twice on purpose. `checkLink()` gives the user a clear message, and the check in `renderBooks()` protects the page from a bad address saved in `localStorage`.

## HTTPS and Secure Contexts

HTTPS (Week 1) encrypts traffic between the browser and the server and proves the site is who it says it is. Without it, anyone on the same network, such as a cafe's Wi-Fi, can read the page or change it on the way, including adding their own scripts.

- GitHub Pages (Week 7) serves `username.github.io` sites over HTTPS automatically. For a custom domain, tick Enforce HTTPS under Settings, Pages.
- On an HTTPS page, the browser blocks scripts, stylesheets and `fetch()` requests that use `http://`. This is called mixed content. Images are switched to `https://` or fail to load. Always write `https://` in CDN and API URLs.
- Some newer browser features, such as reading the user's location or the clipboard, only work in a secure context: a page served over HTTPS, or from your own computer.

Try this in the Console of the demo page:

```javascript
console.log(location.protocol, window.isSecureContext);
```

Checkpoint: The Console shows `http: true`. Live Server uses `http://`, but `127.0.0.1` is your own computer, so the browser treats it as secure. On GitHub Pages, `location.protocol` is `https:`.

## Subresource Integrity

Week 12 added `integrity` and `crossorigin` to the Bootstrap link. These attributes protect you if a CDN is hacked or a file is changed:

- `integrity` holds a hash (a fingerprint) of the exact file you tested. The browser computes the hash of the file it downloads and refuses to use the file if the two do not match.
- `crossorigin="anonymous"` asks the CDN for the file in a way that lets the browser check it. Without it, the file is blocked.

The jQuery tag in every page this term has no `integrity`. In the demo's `index.html`, replace it with:

```html
  <script src="https://code.jquery.com/jquery-4.0.0.min.js"
    integrity="sha384-fgGyf7Mo7DURSOMnOy7ed+dkq5Job205Gnzu6QIg0BOHKaqt4D76Dt8VlDCzcMHV"
    crossorigin="anonymous"></script>
```

To see the protection work, change one character inside the `integrity` value and reload.

Checkpoint: With the correct hash, the page works as before. With one character changed, the Console shows a "Failed to find a valid digest in the 'integrity' attribute" error followed by `$ is not defined`, and no button works. Put the correct hash back.

Getting a hash:

- Many CDNs, including jsDelivr, show a copy button for the full tag with `integrity` included.
- srihash.org computes the hash for any file URL.
- A hash matches one exact version. Always link to a numbered version such as `jquery-4.0.0.min.js`, and change the URL and the hash together.

## Content Security Policy

`.text()` stops XSS in your own code, but one missed `.html()` is enough for an attack. A Content Security Policy (CSP) is a second lock: a list of places the page may load files from. The browser blocks everything else, including inline code an attacker injects.

A static site on GitHub Pages sets its policy with a `meta` tag. Add this to the demo's `index.html`, right after the viewport `meta` tag:

```html
  <meta http-equiv="Content-Security-Policy"
    content="default-src 'self'; script-src 'self' https://code.jquery.com; style-src 'self' https://cdn.jsdelivr.net; img-src 'self' data:">
```

| Directive | Allows |
| --- | --- |
| `default-src 'self'` | Files from your own site only, for anything not listed below |
| `script-src` | Scripts from your site and the jQuery CDN |
| `style-src` | Stylesheets from your site and jsDelivr (Bootstrap) |
| `img-src` | Images from your site, plus `data:` images, which Bootstrap's CSS uses for small icons |
| `connect-src` | Where `fetch()` and `$.getJSON()` may send requests (add `https://openlibrary.org` if your page uses it) |

Without `'unsafe-inline'`, the policy also blocks `<script>` blocks inside the HTML, `onclick="..."` attributes, `javascript:` links, and `style="..."` attributes. jQuery's `.css()`, `.hide()` and `.animate()` still work, because they set styles from your script file. Keeping JavaScript in separate files and attaching listeners with `.on()` (Weeks 4 and 11) is what makes a strict policy possible.

Now post `<img src="x" onerror="alert('Hacked')">` and then `<script>alert('Hacked')</script>` with Post Unsafely again.

Checkpoint: No alert appears. The Console shows errors that executing an inline event handler and an inline script violate the Content Security Policy. Post Safely still works, and the page keeps its Bootstrap styling.

Points to notice:

- The `meta` tag must come before any `link` or `script` tag it should control.
- Live Server adds a small inline script for auto-reload. The policy blocks it, so you may see one extra CSP error and need to refresh by hand. It does not appear on GitHub Pages.
- When something stops working after adding a policy, read the Console: each error names the blocked file and the directive to change.
- CSP does not replace `.text()`. Use both.

## Keeping Libraries Updated

Libraries have security bugs too, and they are fixed in new versions:

- jQuery versions before 3.5.0 could run code from HTML passed to `.html()` and `.append()`, even after the HTML had been cleaned. Old versions are still found on many sites.
- jQuery 4.1.0, released on 17 November 2026, fixes a selector bug that could freeze the page with a specially crafted selector. The 3.x line now receives only critical fixes.
- Bootstrap 5.3.9 was released on 11 November 2026.

Habits for your projects:

- Link to an exact version, so the hash matches and nothing changes without you knowing.
- Before deploying, check the library's website or blog for newer versions, and read the release notes for security fixes and breaking changes.
- To update, change the version in the URL, replace the `integrity` hash, and test the page. In the Console, `$.fn.jquery` shows which jQuery version loaded.

## Exercise 2: Lock Down the Book Club Page

Your page from Exercise 1 now handles data safely. In this exercise, you control how it loads its files. Continue in your `bookclub-secure` folder.

### Step 1: Update jQuery with Integrity

Replace the jQuery `script` tag in `index.html` with:

```html
  <script src="https://code.jquery.com/jquery-4.1.0.min.js"
    integrity="sha384-UGSi5euAzE1p4sK41+yKs3vtdPcidmaW6fY2NUITZkjIPyMVUUYB/BV4A5Oa8uu2"
    crossorigin="anonymous"></script>
```

Checkpoint: The page works as before, and `$.fn.jquery` in the Console shows `"4.1.0"`. Change one character of the hash and reload: no cards appear and the Console shows the integrity error. Put the correct hash back.

### Step 2: Add a Content Security Policy

Add this right after the viewport `meta` tag:

```html
  <meta http-equiv="Content-Security-Policy"
    content="default-src 'self'; script-src 'self' https://code.jquery.com; style-src 'self' https://cdn.jsdelivr.net; img-src 'self' data:">
```

Checkpoint: The books, genre buttons and form all work. As soon as the page loads, the Console shows a CSP error about an inline event handler, and the Back to top button at the bottom does nothing. Run this in the Console:

```javascript
$("#message").html('<img src="x" onerror="alert(1)">');
```

No alert appears. Even code that bypasses `.text()` cannot run inline code now.

### Step 3: Move the Inline Handler

The volunteer's Back to top button uses an `onclick` attribute, which the policy blocks. In `index.html`, remove the `onclick` attribute and give the button an `id`:

```html
    <button type="button" id="back-to-top" class="btn btn-link p-0">Back to top</button>
```

In `books.js`, add the listener before the line `const genres = ...`:

```javascript
  $("#back-to-top").on("click", () => window.scrollTo(0, 0));
```

Checkpoint: Reload. The Console shows no CSP errors (apart from Live Server's, if it appears). Scroll down and click Back to top: the page scrolls to the top.

### Solution

`index.html`, changed parts only:

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="Content-Security-Policy"
    content="default-src 'self'; script-src 'self' https://code.jquery.com; style-src 'self' https://cdn.jsdelivr.net; img-src 'self' data:">
  <title>Northside Book Club</title>
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
    integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB"
    crossorigin="anonymous">
  <link rel="stylesheet" href="styles.css">
</head>
```

```html
  <footer class="container pb-4">
    <button type="button" id="back-to-top" class="btn btn-link p-0">Back to top</button>
  </footer>

  <script src="https://code.jquery.com/jquery-4.1.0.min.js"
    integrity="sha384-UGSi5euAzE1p4sK41+yKs3vtdPcidmaW6fY2NUITZkjIPyMVUUYB/BV4A5Oa8uu2"
    crossorigin="anonymous"></script>
  <script src="books.js"></script>
</body>
```

`books.js` is the Exercise 1 Solution plus the `#back-to-top` listener from Step 3.

**Challenge:** Check your own term project before the Week 15 presentations. Fix every "No" in this list, then deploy and test the live site on GitHub Pages.

| Check | How to test |
| --- | --- |
| Outside data is shown with `.text()` or `textContent` | Search your files for `.html(`, `innerHTML` and `` `< `` inside `.append(` |
| Saved data is checked when loaded | Save `"not json"` under each key in the Application panel and reload |
| No passwords, keys or personal data in code or storage | Read your files and the Application panel |
| Every CDN file has `integrity` and `crossorigin` | Read the `head` and the end of `body` |
| Libraries are recent, exact versions | Compare with each library's website |
| The page has a working CSP | No CSP errors in the Console on the live site |
| Every URL uses `https://` | No mixed-content warnings in the Console on the live site |

## References

- Delamater, M. (2020). Murach's JavaScript and jQuery (4th ed.). Mike Murach & Associates.
- MDN Web Docs, Cross-site scripting (XSS): https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS
- MDN Web Docs, Content Security Policy (CSP): https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP
- MDN Web Docs, Subresource Integrity: https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity
- MDN Web Docs, Mixed content: https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content
- OWASP, Cross Site Scripting Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- GitHub Docs, Securing your GitHub Pages site with HTTPS: https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https
- jQuery Blog, jQuery 4.1.0 and 3.8.0 Released: https://blog.jquery.com/2026/11/17/jquery-4-1-0-and-3-8-0-released-passing-the-torch/
