# Week 13: Forms and Data Validation

Forms are how users send data to a web application: sign-ups, orders, searches, and comments. This week covers reading form values, checking them with HTML's built-in validation, adding your own rules with JavaScript, and showing clear error messages with Bootstrap. 

## Why Validate Forms

Users make mistakes: they skip a field, mistype an email address, or enter an age in negative (-10). Data validation means checking each value before the application uses it.

Validation in the browser (client-side validation) gives instant feedback. The user sees what is wrong right away and fixes it before anything is sent.

Client-side validation is for the user's convenience only. It is not protection. Anyone can open DevTools, delete a `required` attribute, and submit the form, or send data to the server without using the form at all. A real application must check every value again on the server. 

## Demo Files Setup

Every theory example in this lecture runs on one demo page, a member sign-up form styled with Bootstrap. Create a folder named `forms-demo` with the two files below, and open `index.html` with Live Server.

Given: `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Forms Demo</title>
  <link rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
    integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB"
    crossorigin="anonymous">
</head>
<body>
  <main class="container py-4">
    <h1 class="h3 mb-3">Join the Northside Book Club</h1>

    <p id="result" class="alert alert-success d-none"></p>

    <form id="signup">
      <div class="mb-3">
        <label for="name" class="form-label">Full name</label>
        <input type="text" id="name" class="form-control" required minlength="2">
        <div class="invalid-feedback">Enter your name (at least 2 characters).</div>
      </div>

      <div class="mb-3">
        <label for="email" class="form-label">Email</label>
        <input type="email" id="email" class="form-control" required>
        <div class="invalid-feedback">Enter an email address such as maya@example.com.</div>
      </div>

      <div class="mb-3">
        <label for="age" class="form-label">Age</label>
        <input type="number" id="age" class="form-control" required min="13" max="120">
        <div class="invalid-feedback">Members must be 13 or older.</div>
      </div>

      <div class="mb-3">
        <p class="form-label">Preferred meeting</p>
        <div class="form-check">
          <input type="radio" id="tuesday" name="meeting" value="Tuesday" class="form-check-input" required>
          <label for="tuesday" class="form-check-label">Tuesday</label>
        </div>
        <div class="form-check">
          <input type="radio" id="thursday" name="meeting" value="Thursday" class="form-check-input">
          <label for="thursday" class="form-check-label">Thursday</label>
        </div>
      </div>

      <div class="mb-3">
        <label for="password" class="form-label">Password</label>
        <input type="password" id="password" class="form-control" required minlength="8">
        <div class="invalid-feedback">Use at least 8 characters.</div>
      </div>

      <div class="mb-3">
        <label for="confirm-password" class="form-label">Confirm password</label>
        <input type="password" id="confirm-password" class="form-control" required>
        <div class="invalid-feedback">Enter the same password again.</div>
      </div>

      <div class="form-check mb-3">
        <input type="checkbox" id="agree" class="form-check-input" required>
        <label for="agree" class="form-check-label">I agree to the club rules</label>
        <div class="invalid-feedback">You must agree before joining.</div>
      </div>

      <div class="d-flex gap-2">
        <button type="submit" class="btn btn-primary">Join</button>
        <button type="button" id="show-values" class="btn btn-outline-secondary">Show Values</button>
        <button type="button" id="check" class="btn btn-outline-secondary">Check Validity</button>
      </div>
    </form>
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

The page uses Bootstrap's form classes:

| Class | Used on | What it does |
| --- | --- | --- |
| `form-label` | `label` | Spacing and weight for a field's label |
| `form-control` | `input`, `textarea` | Full-width text box with Bootstrap styling |
| `form-select` | `select` | Styled drop-down list |
| `form-check`, `form-check-input`, `form-check-label` | Wrapper, checkbox or radio, label | Lines up a checkbox or radio with its label |
| `invalid-feedback` | `div` after a field | Error message, hidden until the field is shown as invalid |

Each `label` has a `for` attribute that matches its field's `id`. Clicking the label moves the cursor to the field, and screen readers read the label when the field gets focus. Every field in a form should have one.

Only the Bootstrap CSS is loaded. Forms need no Bootstrap JavaScript.

Checkpoint: The page shows the sign-up form with seven fields and three buttons. No error messages are visible.

## Reading Form Values

Week 11 used `.val()` to read a text box. Different controls are read in different ways:

| Control | How to read it | Result |
| --- | --- | --- |
| Text, email, password, `textarea` | `$("#name").val()` | A string |
| Number | `Number($("#age").val())` | `.val()` gives a string; convert it (Week 8) |
| `select` | `$("#genre").val()` | The `value` of the chosen `option` (its text if it has no `value`) |
| Checkbox | `$("#agree").prop("checked")` | `true` or `false` |
| Radio group | `$("input[name='meeting']:checked").val()` | The chosen radio's `value`, or `undefined` if none is chosen |

Add this inside the ready function:

```javascript
  $("#show-values").on("click", () => {
    const name = $("#name").val().trim();
    const age = Number($("#age").val());
    const meeting = $("input[name='meeting']:checked").val();
    const agreed = $("#agree").prop("checked");

    console.log(name, age, meeting, agreed);
  });
```

Points to notice:

- `.trim()` removes spaces from both ends. Users often type a space by accident.
- Radio buttons in one group share the same `name`. The selector `input[name='meeting']` finds the group, and `:checked` keeps only the chosen one.
- `.prop("checked")` reads the checkbox's current state. `.attr("checked")` reads the attribute written in the HTML, which does not change when the user clicks, so use `.prop()` for checkboxes and radios.

Checkpoint: Type "  Maya  " as the name, 34 as the age, choose Thursday, tick the checkbox, and click Show Values. The Console shows `Maya 34 Thursday true`, with no extra spaces around Maya.

## HTML Validation Attributes

HTML can check many rules with no JavaScript at all. Add attributes to a field:

| Attribute | Rule | Example in the demo |
| --- | --- | --- |
| `required` | The field cannot be empty | Every field |
| `type="email"` | Must look like an email address | Email |
| `type="number"` | Must be a number; the browser shows arrows and blocks letters | Age |
| `min`, `max` | Smallest and largest number allowed | Age: 13 to 120 |
| `minlength`, `maxlength` | Fewest and most characters allowed | Name: at least 2; Password: at least 8 |

`required` works on every control. On a radio group, putting it on one radio makes the whole group required. On a checkbox, the box must be ticked.

When a form has these attributes, the browser checks them when the form is submitted. If a value breaks a rule, the browser stops the submit, shows a small message bubble next to the first problem field, and moves the cursor there.

A `pattern` attribute also exists for format rules, such as a code like `NBC-1234`. It uses regular expressions, which this course does not cover.

Limits to know: `type="email"` only checks the basic shape, so `maya@example` passes; a field of only spaces passes `required` (the exercise fixes this); and the browser's bubbles cannot be styled.

Checkpoint: Click Join with the form empty. The browser shows a bubble on Full name and nothing is submitted. Fill in Full name and click Join again: the bubble moves to Email. Type `maya` as the email and click Join: the bubble asks for an `@`.

## The Constraint Validation API

The browser's validation is also available to JavaScript. This set of properties and methods is called the Constraint Validation API. It belongs to DOM elements, not jQuery selections, so first get the DOM element out of the selection with `[0]`:

```javascript
const form = $("#signup")[0];      // the form element itself
const email = $("#email")[0];      // the input element itself
```

A jQuery selection is a collection, and `[0]` gives its first element, the same object `document.querySelector()` returns.

Add this inside the ready function:

```javascript
  const form = $("#signup")[0];

  $("#check").on("click", () => {
    const email = $("#email")[0];

    console.log("Form valid:", form.checkValidity());
    console.log("Email valid:", email.validity.valid);
    console.log("Missing:", email.validity.valueMissing, "Wrong type:", email.validity.typeMismatch);
    console.log(email.validationMessage);
  });
```

- `checkValidity()` returns `true` if the element passes all its rules. On a form, it checks every field in the form.
- `validationMessage` is the browser's message for the field, the same text the bubble shows.
- `validity` is an object of `true`/`false` properties that say which rule failed:

| Property | `true` when |
| --- | --- |
| `valueMissing` | A `required` field is empty |
| `typeMismatch` | The value does not fit `type="email"` or `type="url"` |
| `tooShort` | Fewer characters than `minlength` |
| `rangeUnderflow`, `rangeOverflow` | A number below `min` or above `max` |
| `customError` | Your own rule failed (next section) |
| `valid` | No rule failed |

Checkpoint: Click Check Validity with the form empty. The Console shows `Form valid: false`, `Email valid: false`, and `Missing: true Wrong type: false`. Type `maya` in Email and click again: now `Missing: false Wrong type: true`. The message text depends on your browser.

## Custom Rules with setCustomValidity()

Some rules cannot be written as attributes. The confirm-password field must match the password field, and HTML has no attribute for that. `setCustomValidity(message)` marks a field as invalid with your own message. An empty string marks it valid again.

Add this inside the ready function:

```javascript
  $("#password, #confirm-password").on("input", () => {
    const confirmInput = $("#confirm-password")[0];

    if ($("#confirm-password").val() !== $("#password").val()) {
      confirmInput.setCustomValidity("Passwords do not match.");
    } else {
      confirmInput.setCustomValidity("");
    }
  });
```

Points to notice:

- The `input` event (Week 9) fires on every keystroke. Listening on both fields keeps the rule correct even if the user goes back and changes the first password.
- A custom error stays until you clear it. Forgetting `setCustomValidity("")` leaves the field invalid forever, however the user fixes it.
- The variable is named `confirmInput`, not `confirm`, because `confirm` is already a `window` method (Week 9).
- The custom message is what the browser bubble and `validationMessage` show.

Checkpoint: Type `secret123` as the password and `secret12` as the confirmation, then click Join (fill the earlier fields first). The bubble says "Passwords do not match." Add the `3` and click again: the form gets past the confirmation field.

## Validating on Submit with Bootstrap Styles

The browser's bubbles show one message at a time and cannot be styled. Bootstrap's validation styles show every message at once, in red under each field. To use them:

1. Add `novalidate` to the form. The browser still knows the rules and `checkValidity()` still works, but it no longer blocks the submit or shows bubbles. Your script takes over.
2. In a `submit` listener, stop the normal submit with `event.preventDefault()` (Week 11) and call `checkValidity()`.
3. If the form is invalid, add the class `was-validated` to the form. Bootstrap then colors each field red or green and shows the `invalid-feedback` message under each invalid field.

Change the form tag in `index.html`:

```html
    <form id="signup" novalidate>
```

Add this inside the ready function:

```javascript
  $("#signup").on("submit", function (event) {
    event.preventDefault();

    if (!this.checkValidity()) {
      $(this).addClass("was-validated");
      $(this).find(":invalid").first().trigger("focus");
      return;
    }

    $("#result").text(`Welcome, ${$("#name").val().trim()}!`).removeClass("d-none");
    this.reset();
    $(this).removeClass("was-validated");
  });
```

How it works:

- Inside a regular `function` listener, `this` is the DOM element (Week 11), so `this.checkValidity()` works without `[0]`. `$(this)` wraps it for jQuery methods.
- The `return` inside the `if` is a guard clause (Week 5): an invalid form stops here.
- `:invalid` is a CSS pseudo-class that matches every field failing a rule. `.first()` keeps the first one, and `.trigger("focus")` moves the cursor there, which helps keyboard and screen-reader users.
- Once `was-validated` is on the form, the colors update live as the user types, including custom errors. Errors appear only after the first submit attempt, so the user is not shown red fields before they start.
- After a successful submit, `this.reset()` clears every field back to its starting value, and removing `was-validated` clears the colors. `reset()` is a DOM method, so it is called on `this`, not on `$(this)`.
- The result paragraph starts with `d-none`, so it is shown by removing the class (Week 12). In a real application, the valid branch would send the data to a server, for example with `fetch()` (Week 10).

Checkpoint: Reload and click Join with the form empty. Every field turns red with its message, and the cursor moves to Full name. Fill in the fields one at a time: each turns green as soon as it is valid. Make the passwords different: Confirm password stays red. When everything is valid, Join shows "Welcome, Maya!" and the form clears.

## Exercise: Suggest a Book

The Northside Book Club wants members to suggest new books for the reading list. Add a Suggest a Book form to your Week 12 Exercise 2 page. A valid suggestion is added to the list right away, and an invalid one shows clear messages. A title that is already on the list must be rejected.

Make a copy of your Week 12 Exercise 2 folder. `styles.css` does not change. If your Week 12 `books.js` is incomplete, use the Week 12 Exercise 2 Solution; it is repeated in full at the start of this exercise's Solution, so you only need to add the new code.

### Step 1: Add the Form

Given: in `index.html`, add this section right after the closing tag of the `#votes` section, inside `main`:

```html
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

          <div class="col-12">
            <button type="submit" class="btn btn-primary">Suggest Book</button>
          </div>
        </form>
      </div>
    </section>
```

The form uses the Week 12 grid (`row g-3`, column classes), so fields sit side by side on wide screens and stack on phones. The first `option` has an empty `value`, so the `required` `select` fails until a real genre is chosen. Poetry is not a current genre, so suggesting a poetry book should add a new genre button.

Checkpoint: The form appears under Votes. Because of `novalidate` and no script yet, clicking Suggest Book just reloads the page.

### Step 2: Validate on Submit

Add a submit listener inside the ready function, before the line `const genres = ...`:

```javascript
  $("#suggest-form").on("submit", function (event) {
    event.preventDefault();

    $("#title, #author").each(function () {
      $(this).val($(this).val().trim());
    });

    if (!this.checkValidity()) {
      $(this).addClass("was-validated");
      $(this).find(":invalid").first().trigger("focus");
      return;
    }

    console.log("Valid suggestion");
  });
```

The `.each()` loop trims the two text fields and writes the clean value back, so a field of only spaces becomes empty and fails `required`.

Checkpoint: Click Suggest Book with the form empty. All four fields turn red with their messages, and the cursor moves to Title. Type `12.5` in Pages: it stays red, because only whole numbers are allowed. Type three spaces in Author: it stays red after submit. Fill in every field correctly and click again: the Console shows "Valid suggestion".

### Step 3: Add the Book to the List

Write `addSuggestion()`, after `nudge()`. It builds a book object from the form, adds it to the `books` array (Week 10), adds a genre button if the genre is new, and redraws the list.

```javascript
  function addSuggestion() {
    const book = {
      title: $("#title").val(),
      author: $("#author").val(),
      genre: $("#genre").val(),
      pages: Number($("#pages").val())
    };

    books.push(book);

    if (!genres.has(book.genre)) {
      genres.add(book.genre);
      addGenreButton(book.genre);
    }

    renderBooks(books);
    showMessage(`Thank you! ${book.title} was added to the list.`);
  }
```

`genres` is the Set from Week 10, declared near the end of the ready function. The function only runs after a submit, by which time `genres` exists.

In the submit listener, replace the `console.log()` line with:

```javascript
    addSuggestion();
    this.reset();
    $(this).removeClass("was-validated");
```

Checkpoint: Suggest "Night Verses" by June Park, Poetry, 120 pages. A seventh card fades in at the end of the list, a Poetry button appears, the green message thanks you, and the form clears with no red or green colors. Click Poetry: only Night Verses is shown.

### Step 4: Reject a Title Already on the List

HTML has no attribute for "not already on the list", so this is a custom rule. Write `checkTitle()`, after `addSuggestion()`:

```javascript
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
```

- `find()` returns the first matching book, or `undefined` if there is none.
- Both titles are changed to lowercase, so "glass harbor" counts as a duplicate of "Glass Harbor".
- Changing the `invalid-feedback` text tells the user which rule failed.

Run the check on every keystroke, and once more on submit. Add the listener after `checkTitle()`:

```javascript
  $("#title").on("input", checkTitle);
```

In the submit listener, call it after the trimming loop and before `checkValidity()`:

```javascript
    checkTitle();
```

Checkpoint: Type `glass harbor` in Title and submit. Title turns red with "This book is already on the reading list." Change it to `Glass Harbors`: the message changes back and the field turns green as you type. Suggest Night Verses again after adding it once: it is rejected, because new books are in `books` too.

### Solution

```javascript
// books.js

$(function () {
  $.fx.off = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  const books = [
    { title: "The Silent Orchard", author: "Lena Hart", genre: "Mystery", pages: 312 },
    { title: "Paper Moons", author: "Omar Reyes", genre: "Fantasy", pages: 458 },
    { title: "Field Notes", author: "Priya Nand", genre: "Nonfiction", pages: 224 },
    { title: "The Last Ferry", author: "Sam Okafor", genre: "Mystery", pages: 276 },
    { title: "Glass Harbor", author: "Ines Duarte", genre: "Fantasy", pages: 390 },
    { title: "Small Habits", author: "Theo Lund", genre: "Nonfiction", pages: 198 }
  ];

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

  function addSuggestion() {
    const book = {
      title: $("#title").val(),
      author: $("#author").val(),
      genre: $("#genre").val(),
      pages: Number($("#pages").val())
    };

    books.push(book);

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

  const genres = new Set(books.map((book) => book.genre));

  addGenreButton("All");
  genres.forEach((genre) => addGenreButton(genre));

  renderBooks(books);
});
```

Suggestions live only in the `books` array, so they disappear when the page reloads. Saving them would use `localStorage` and JSON, as the votes did in Week 10.

**Challenge:** Add an optional "Why should the club read it?" box that allows at most 150 characters. Under it, show a live counter such as "42 / 150" that turns red when more than 130 characters are used. The counter must go back to "0 / 150" after a successful suggestion. The reason does not need to be saved.

Add this field to the form in `index.html`, just before the column holding the Suggest Book button:

```html
          <div class="col-12">
            <label for="reason" class="form-label">Why should the club read it? (optional)</label>
            <textarea id="reason" class="form-control" rows="2" maxlength="150"></textarea>
            <div id="reason-count" class="form-text">0 / 150</div>
          </div>
```

`form-text` is Bootstrap's class for small gray help text under a field. The box has no `required`, so it is valid when empty.

Add `updateCount()` and its listener after the `#title` listener:

```javascript
  function updateCount() {
    const length = $("#reason").val().length;

    $("#reason-count")
      .text(`${length} / 150`)
      .toggleClass("text-danger", length > 130);
  }

  $("#reason").on("input", updateCount);
```

`.toggleClass()` with a second argument adds the class when the argument is `true` and removes it when it is `false`. `text-danger` is Bootstrap's red text color.

Finally, call `updateCount();` in the submit listener, right after `this.reset();`. `reset()` clears the box but does not fire an `input` event, so without this call the counter would still show the old count.

## References

- Delamater, M. (2020). Murach's JavaScript and jQuery (4th ed.). Mike Murach & Associates.
	- Chapter 10: How to work with forms and data validation
- W3Schools, JavaScript Form Validation: https://www.w3schools.com/js/js_validation.asp
- Bootstrap 5.3 Documentation, Validation: https://getbootstrap.com/docs/5.3/forms/validation/

