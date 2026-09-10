# Building the Page with JavaScript
### A JavaScript lesson for young coders

---

Last time we learned how to *find* things on a page. Today we learn how to **build brand-new things** and add them to the page with JavaScript.

---

## 1. Making a new element: `document.createElement()`

You tell JavaScript what kind of HTML tag you want, and it builds one for you.

```js
let newItem = document.createElement("li"); // makes a fresh <li>
```

**Important:** This new element is invisible for now — it's like building a Lego brick that's still in your hand. It isn't stuck onto the page yet.

---

## 2. Adding text: `.textContent`

Every element can hold text. We read and change it with `.textContent`.

**Set** some text (put text in):
```js
newItem.textContent = "Buy milk";
```

**Get** the text back (read what's inside):
```js
console.log(newItem.textContent); // "Buy milk"
```

---

## 3. Sticking it onto the page: `parentNode.appendChild()`

Now we snap our new brick onto the page. We choose a **parent** (a box already on the page) and append our element **inside** it.

```html
<ul id="shoppingList"></ul>
```

```js
let list = document.getElementById("shoppingList");
list.appendChild(newItem); // <li>Buy milk</li> appears inside the <ul>
```

Now the page shows:
```html
<ul id="shoppingList">
  <li>Buy milk</li>
</ul>
```

**Memory trick:** *appendChild* = add a **child** *inside* the parent.

---

## Children vs Siblings 👨‍👩‍👧‍👦

This trips up lots of coders, so let's make it clear.

- A **child** goes **inside** another element.
- **Siblings** sit **next to each other**, inside the *same* parent.

```html
<ul id="shoppingList">   <!-- the PARENT -->
  <li>Buy milk</li>      <!-- child of the ul... -->
  <li>Buy bread</li>     <!-- ...and a SIBLING of "Buy milk" -->
</ul>
```

When you `appendChild` two `<li>`s to the same `<ul>`, those two `<li>`s become **siblings** (same parent), and each one is a **child** of the `<ul>`.

> Think of a family: the `<ul>` is the parent. Every `<li>` you append is one of its children. The children are siblings to each other. 👪

---

## 4. Functions that take **parameters**

A **parameter** is a little empty slot you leave in a function so it can work with *different* information each time.

```js
function greet(name) {      // "name" is the parameter (the empty slot)
  console.log("Hello, " + name + "!");
}

greet("Ada");   // Hello, Ada!
greet("Ben");   // Hello, Ben!
```

The value you hand in (`"Ada"`, `"Ben"`) is called an **argument**. Same function, different results — that's the magic of parameters!

---

## 5. Getting something back: the `return` keyword

Sometimes we don't just want a function to *print* — we want it to **hand us back an answer** we can use later. That's what `return` does.

```js
function add(a, b) {
  return a + b;   // hand the answer back
}

let total = add(3, 4);
console.log(total); // 7
```

The `return` value gets stored in `total`, so we can use it anywhere.

### What if there's no `return`?

If a function doesn't `return` anything, it gives back **`undefined`**.

```js
function sayHi() {
  console.log("Hi!");
}

let result = sayHi();
console.log(result); // undefined  (it printed, but returned nothing)
```

**Memory trick:** No `return` = the function hands back an empty **undefined**.

---

## Your turn! Mini challenge 🧠

1. Create a new `<p>` element.
2. Set its text to `"I built this with JavaScript!"`.
3. Append it inside `<div id="app"></div>`.
4. Write a function `double(number)` that **returns** the number times 2, and log `double(5)`.

<details>
<summary><b>Facilitator answer key</b></summary>

```js
let para = document.createElement("p");
para.textContent = "I built this with JavaScript!";
document.getElementById("app").appendChild(para);

function double(number) {
  return number * 2;
}
console.log(double(5)); // 10
```

</details>

---

## The one-sentence summary

> Use **`createElement`** to build, **`.textContent`** to fill with words, and **`appendChild`** to add it *inside* a parent — and give functions **parameters** to stay flexible and **`return`** to hand back answers.
