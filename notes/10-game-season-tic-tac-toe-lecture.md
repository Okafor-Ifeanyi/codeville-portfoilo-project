# Game Season: Building Tic-Tac-Toe
### A JavaScript build-along for young coders

---

Time to put everything together — the DOM, events, functions, and loops — to build a real game you can play: **Tic-Tac-Toe!** ❌⭕

We'll build it in stages, just like real programmers do.

---

## Part 1: The game and its rules

**Tic-Tac-Toe** is played on a 3×3 grid.

- Two players take turns: **X** and **O**.
- On your turn, you put your mark in an empty square.
- The first player to get **three in a row** — across, down, or diagonally — **wins**.
- If every square is full and nobody has three in a row, it's a **draw**.

### The board, with square numbers (a map)

We'll give every square a number, starting at **0** (just like array indexes!):

```
 0 | 1 | 2
---+---+---
 3 | 4 | 5
---+---+---
 6 | 7 | 8
```

Keep this map handy — we'll use these numbers to check for winners later.

---

## Part 2: Writing the HTML (the bones of the game)

We need 9 clickable squares (buttons), a place to show messages, and a restart button.

```html
<h1>Tic-Tac-Toe</h1>
<p id="status">X's turn</p>

<div id="board">
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
  <button class="cell"></button>
</div>

<button id="restart">Restart</button>
```

Nine buttons, all sharing the class **`cell`** — that shared class lets us grab them all at once later.

---

## Part 3: Coding the CSS (making it look like a game)

We turn the board into a 3×3 grid and make the squares big and clickable.

```css
#board {
  display: grid;
  grid-template-columns: repeat(3, 100px); /* 3 columns, 100px each */
  gap: 5px;
}

.cell {
  width: 100px;
  height: 100px;
  font-size: 40px;   /* big X and O */
  cursor: pointer;
}
```

`display: grid` with 3 columns automatically arranges our 9 buttons into that neat 3×3 shape.

---

## Part 4: Setting up the JavaScript

### Step 1 — Remember whose turn it is

We use a variable, **`lastValue`**, to hold the mark for the current turn. We start with **X**.

```js
let lastValue = "X"; // X always goes first
```

### Step 2 — Grab all the buttons

Remember the shared class `cell`? Now it pays off:

```js
let cells = document.querySelectorAll(".cell");
```

### Step 3 — Check they're really there, then clean up

Before building more, let's *make sure* we grabbed the buttons by peeking in the console:

```js
console.log(cells); // should show all 9 buttons
```

Once we've confirmed it works, we **remove that `console.log`** — it was just a quick check, and we don't need it cluttering our code.

---

## Part 5: Making the squares playable

We **loop through every button** and give each one a click listener.

```js
cells.forEach(function (cell) {
  cell.addEventListener("click", function () {

    // 1. Only play on an EMPTY square
    if (cell.textContent === "") {

      // 2. Put the current player's mark in the square
      cell.textContent = lastValue;

      // 3. Switch turns: X becomes O, O becomes X
      if (lastValue === "X") {
        lastValue = "O";
      } else {
        lastValue = "X";
      }

      // 4. Check the game (these two are coming next lesson!)
      // checkGameStatus();
      // checkDraw();
    }

  });
});
```

Let's read that like a story:
- **Is the square empty?** If someone already played there, do nothing.
- **Stamp the mark** using `lastValue` (X or O).
- **Flip the turn** so the other player goes next.
- **Check for a winner or a draw** — but those two functions don't exist *yet*.

> **About those commented-out lines:** We wrote `// checkGameStatus();` and `// checkDraw();` with `//` in front so they're switched **off** for now. They are a *promise* of code we'll write in the next lesson. For now they just remind us: *"a winner-check and a draw-check belong right here."*

---

## Part 6: Restarting the game

Players will want to play again! We clear every square and set the turn back to X.

```js
let restartButton = document.getElementById("restart");

restartButton.addEventListener("click", function () {
  cells.forEach(function (cell) {
    cell.textContent = "";   // wipe every square
    cell.disabled = false;   // make squares clickable again
  });
  lastValue = "X";           // X starts again
});
```

---

## Part 7: The winner and draw functions (next lesson)

Now we keep our promise and write the two functions we commented out.

### The winning combinations

Using our number map, here are all 8 ways to win:

```js
const winningCombos = [
  [0, 1, 2], [3, 4, 5], [6, 7, 8], // the three rows
  [0, 3, 6], [1, 4, 7], [2, 5, 8], // the three columns
  [0, 4, 8], [2, 4, 6]             // the two diagonals
];
```

### `checkGameStatus()` — did someone win?

We look at each winning line. If all three of its squares hold the **same** mark (and aren't empty), that player wins!

```js
function checkGameStatus() {
  for (let i = 0; i < winningCombos.length; i++) {
    let combo = winningCombos[i];

    let a = cells[combo[0]].textContent;
    let b = cells[combo[1]].textContent;
    let c = cells[combo[2]].textContent;

    // all three the same, and not empty?
    if (a !== "" && a === b && b === c) {
      console.log(a + " wins!");
      disableButtons();
      return true; // stop checking — we found a winner
    }
  }
  return false; // no winner yet
}
```

### `disableButtons()` — freeze the board when the game is won

Once someone wins, nobody should be able to keep playing.

```js
function disableButtons() {
  cells.forEach(function (cell) {
    cell.disabled = true; // turn every square off
  });
}
```

### `checkDraw()` — is the board full with no winner?

If every square is filled and `checkGameStatus()` didn't find a winner, it's a draw.

```js
function checkDraw() {
  let allFilled = true;

  cells.forEach(function (cell) {
    if (cell.textContent === "") {
      allFilled = false; // found an empty square, so not full
    }
  });

  if (allFilled) {
    console.log("It's a draw!");
  }
}
```

### Finally — switch the checks ON

Now that the functions exist, go back to Part 5 and **remove the `//`** in front of the two calls so they actually run after each move:

```js
      checkGameStatus();
      checkDraw();
```

> **Order matters:** check for a **win first**, then a **draw** — because a full board *with* three-in-a-row is a win, not a draw.

---

## Your turn! Mini challenge 🧠

1. Look at the board map. Which three numbers make the **middle row**?
2. Which three numbers make a **diagonal**?
3. In the click code, why do we check `if (cell.textContent === "")` *before* placing a mark?

<details>
<summary><b>Facilitator answer key</b></summary>

1. The middle row is **[3, 4, 5]**.
2. A diagonal is **[0, 4, 8]** or **[2, 4, 6]**.
3. So players can't overwrite a square that's already taken — you can only play on an **empty** square.

</details>

---

## The one-sentence summary

> Tic-Tac-Toe = HTML buttons + CSS grid + JavaScript that loops the buttons, listens for clicks, stamps **X**/**O** by flipping `lastValue`, and calls `checkGameStatus()` and `checkDraw()` to decide when someone wins or the board is full.
