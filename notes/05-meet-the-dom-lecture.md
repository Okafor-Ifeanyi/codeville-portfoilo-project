# Meet the DOM: Reaching Into the Page
### A JavaScript lesson for young coders

---

## JavaScript vs the DOM — what's the difference?

- **JavaScript** is the *language* you speak. It's the words and grammar.
- The **DOM** (Document Object Model) is the *page itself, turned into a map* that JavaScript can reach into and change.

> Think of it like a TV. 📺 The **DOM** is the TV and its on-screen menu (everything you could change). **JavaScript** is the remote control you use to change it.

When a webpage loads, the browser builds the DOM: a tidy tree of every heading, button, image, and box on the page. JavaScript can then find those pieces and change them.

---

## The two biggest boxes: `window` and `document`

- **`window`** = the *whole browser window* — the biggest box of all.
- **`document`** = the *page inside* the window (your HTML).

Almost everything we do to a page starts with **`document`**.

### Waiting for the page to be ready: `window.onload`

Here's a problem: if JavaScript runs *before* the page has finished loading, it might look for a button that isn't there yet! So we wait.

```js
window.onload = function () {
  console.log("The whole page has finished loading!");
};
```

`window.onload` waits until **everything** is ready (even images), then runs your code.

> **Good to know:** You'll also see `document` used with an event called `DOMContentLoaded`, which runs as soon as the *HTML* is ready (without waiting for big images). Both are ways of saying *"wait until the page is ready before you touch it."*

---

## Finding elements on the page

Let's use a simple HTML **form** as our practice page:

```html
<form id="loginForm">
  <input class="field" id="username" />
  <input class="field" id="password" />
  <button id="goButton">Go</button>
</form>
```

### `document.getElementById()` — grab ONE element by its id

An **id** is a name that belongs to only **one** element. So this gives you exactly one thing back.

```js
let box = document.getElementById("username");
console.log(box); // shows the username input
```

**Memory trick:** *id* = **I**ndividual. One id, one element.

### `document.getElementsByClassName()` — grab a GROUP by class

A **class** can be shared by many elements. So this gives you back a **list** (a group), not just one.

```js
let fields = document.getElementsByClassName("field");
console.log(fields);        // a list of BOTH inputs
console.log(fields.length); // 2
console.log(fields[0]);     // the first one (username)
```

**Memory trick:** *Elements* (with an **s**) means you get **several**.

> Notice the word difference: **getElementById** (Element, no *s*) gives **one**; **getElementsByClassName** (Element**s**, with *s*) gives **many**.

---

## A tidier way to write functions: the arrow `=>`

You already know the classic way to write a function:

```js
function sayHi() {
  console.log("Hi there!");
}
```

There's a shorter, modern style called an **arrow function**:

```js
const sayHi = () => {
  console.log("Hi there!");
};

sayHi(); // Hi there!
```

The `=>` is the "arrow." Read it as *"goes to."* Both functions do the exact same job.

> **For now:** our example functions will only **`console.log`** things — we are *not* returning values yet. (Returning comes in the next lesson!)

---

## Your turn! Mini challenge 🧠

Using this HTML:
```html
<button id="startBtn" class="control">Start</button>
<button id="stopBtn" class="control">Stop</button>
```

1. Grab the Start button by its **id** and log it.
2. Grab **both** buttons by their **class** and log how many there are.

<details>
<summary><b>Facilitator answer key</b></summary>

```js
let start = document.getElementById("startBtn");
console.log(start);

let controls = document.getElementsByClassName("control");
console.log(controls.length); // 2
```

</details>

---

## Homework assignment 📚 — `querySelector` vs `querySelectorAll`

Explore two more powerful ways to find elements, and write down **how they are different**:

- **`document.querySelector("selector")`** → returns the **first** element that matches a CSS selector.
  ```js
  document.querySelector(".field");   // the FIRST element with class "field"
  document.querySelector("#username"); // the element with id "username"
  ```
- **`document.querySelectorAll("selector")`** → returns **ALL** matching elements as a list.
  ```js
  document.querySelectorAll(".field"); // EVERY element with class "field"
  ```

**The difference to write down:** `querySelector` gives you **one** (the first match); `querySelectorAll` gives you **all** of them.

---

## The one-sentence summary

> **JavaScript** is the remote control and the **DOM** is the page it controls — reach into the page with `getElementById` (one) and `getElementsByClassName` (many), after waiting for it to load.
