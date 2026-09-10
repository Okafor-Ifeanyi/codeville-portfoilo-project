# Events: Making the Page React
### A JavaScript lesson for young coders

---

## What is an event?

An **event** is *something that happens* on a page — usually something the **user does**.

> Think of events like doorbells. 🔔 When someone presses the doorbell (an event), you go answer the door (your code runs). Until someone rings it, nothing happens.

Our job as coders is to say: *"When THIS happens, run THAT code."*

---

## Three events you'll use a lot

- **`click`** — the user clicks (or taps) something, like a button.
- **`focus`** — the user *clicks into* a text box, ready to type.
- **`submit`** — the user sends off a form (usually by pressing a Submit button).

---

## Listening for an event: `addEventListener`

We attach a **listener** to an element. It quietly waits for the event, then runs a function.

```js
element.addEventListener("eventName", function () {
  // code that runs when the event happens
});
```

### Example 1: a `click`

```html
<button id="magicBtn">Click me!</button>
```

```js
let button = document.getElementById("magicBtn");

button.addEventListener("click", function () {
  console.log("You clicked the button! 🎉");
});
```

Every time the button is clicked, the message prints. Try clicking it 3 times — you'll get 3 messages!

### Example 2: a `focus`

```html
<input id="nameBox" />
```

```js
let nameBox = document.getElementById("nameBox");

nameBox.addEventListener("focus", function () {
  console.log("The user is about to type...");
});
```

This runs the moment the user clicks *into* the text box.

### Example 3: a `submit` (on a form)

```html
<form id="myForm">
  <input id="email" />
  <button>Send</button>
</form>
```

```js
let form = document.getElementById("myForm");

form.addEventListener("submit", function (event) {
  event.preventDefault(); // stops the page from reloading
  console.log("Form was submitted!");
});
```

> **Handy tip:** Forms normally *reload the page* when submitted. `event.preventDefault()` politely says *"wait, don't reload — let my JavaScript handle it."*

---

## The recipe for every event

1. **Find** the element (e.g. `getElementById`).
2. **Attach** a listener with `addEventListener`.
3. **Write** the function that should run.

Same three steps every single time!

---

## Your turn! Mini challenge 🧠

Using this HTML:
```html
<button id="cheerBtn">Cheer</button>
```

1. Find the button.
2. Add a **click** listener.
3. Make it log `"Hip hip hooray!"` every time it's clicked.

<details>
<summary><b>Facilitator answer key</b></summary>

```js
let cheer = document.getElementById("cheerBtn");

cheer.addEventListener("click", function () {
  console.log("Hip hip hooray!");
});
```

</details>

---

## The one-sentence summary

> An **event** is something that happens (like a **click**, **focus**, or **submit**), and **`addEventListener`** lets you say *"when this happens, run my code."*
