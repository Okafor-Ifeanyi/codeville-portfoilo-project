# Objects With Superpowers: Methods
### A JavaScript lesson for young coders

---

## Quick recap: what is an object?

An **object** stores information as **label: value** pairs, like a little ID card.

```js
let dog = {
  name: "Rex",
  age: 3
};
```

Those labels (`name`, `age`) are called **properties**.

But objects can hold something even cooler than facts — they can hold **actions**.

---

## What is a method?

> When a **function** is stored *inside* an object, we give it a special name: a **method**.

A property is something the object **has**. A method is something the object can **do**.

```js
let dog = {
  name: "Rex",
  bark: function () {
    console.log("Woof woof!");
  }
};

dog.bark(); // Woof woof!
```

See the `()` at the end? That's how we know we're **calling an action**, not just reading a fact.

- `dog.name` → a **property** (a fact: "Rex")
- `dog.bark()` → a **method** (an action: barks!)

---

## The magic word `this`

Inside a method, the word **`this`** means *"the object I belong to."* It lets a method use its own object's facts.

```js
let dog = {
  name: "Rex",
  bark: function () {
    console.log(this.name + " says woof!");
  }
};

dog.bark(); // Rex says woof!
```

Here `this.name` reaches back into the same object and grabs `"Rex"`.

---

## Built-in methods (ones JavaScript gives you for free)

JavaScript already comes with lots of ready-made methods. Here are handy ones for objects:

**`Object.keys()`** — gives you a list of all the *labels* (keys):
```js
let student = { name: "Ada", age: 11, grade: "A" };
console.log(Object.keys(student)); // ["name", "age", "grade"]
```

**`Object.values()`** — gives you a list of all the *values*:
```js
console.log(Object.values(student)); // ["Ada", 11, "A"]
```

**`hasOwnProperty()`** — asks *"does this object have this label?"* (answers true/false):
```js
console.log(student.hasOwnProperty("age"));   // true
console.log(student.hasOwnProperty("email")); // false
```

---

## Adding your own method to an object

You can teach an object a new trick at any time — even after you've made it.

```js
let calculator = {
  result: 0
};

// add a method later:
calculator.add = function (number) {
  this.result = this.result + number;
  console.log("Total is now " + this.result);
};

calculator.add(5); // Total is now 5
calculator.add(3); // Total is now 8
```

We just gave `calculator` a brand-new **`add`** superpower! 🦸

---

## Your turn! Mini challenge 🧠

```js
let cat = {
  name: "Whiskers"
};
```

1. Add a method called `meow` that logs `"<name> says meow!"` (use `this.name`).
2. Call it.
3. Use `Object.keys(cat)` to see what labels the object now has.

<details>
<summary><b>Facilitator answer key</b></summary>

```js
cat.meow = function () {
  console.log(this.name + " says meow!");
};

cat.meow();              // Whiskers says meow!
console.log(Object.keys(cat)); // ["name", "meow"]
```

</details>

---

## The one-sentence summary

> A **method** is a function that lives inside an object — properties are what an object *has*, methods are what it can *do*, and **`this`** lets a method use its own object's information.
