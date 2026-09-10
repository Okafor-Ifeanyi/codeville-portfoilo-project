# Git Branches: Trying Things Safely
### A Git & GitHub lesson for young coders

---

## Why do we need branches?

Imagine you're drawing a comic and it's looking great. Now you want to try a *wild new idea* — but what if it ruins the comic?

Smart move: make a **copy** on a fresh page, try your idea there, and only add it to the real comic if you like it.

> A **branch** in Git is exactly that — a **safe copy** of your project where you can experiment without touching the good version. It's like a **save slot** in a video game. 🎮

The main branch (your "good version") is usually called **`main`**.

---

## Creating and switching branches

**Create a new branch and jump onto it** (all in one command):
```bash
git checkout -b new-feature
```

- `checkout` = "switch to"
- `-b` = "and make a brand-new branch first"

**Switch between branches** you already have:
```bash
git checkout main          # go back to main
git checkout new-feature   # go to your feature branch
```

> On newer Git you can also use `git switch new-feature`. Same idea!

---

## Making changes and saving them (the 3-step Git dance 💃)

Whenever you change files, you save them to Git history in three steps:

1. **Stage** the changes (choose what to save):
   ```bash
   git add .
   ```
2. **Commit** them (take a snapshot, with a message):
   ```bash
   git commit -m "Add a cool new button"
   ```
3. **Push** them up to GitHub (share them online):
   ```bash
   git push
   ```

Then you can open GitHub in your browser and **verify** your changes are there. ✅

---

## Comparing branches

Want to see what's different between your branch and `main`? Ask Git to compare:

```bash
git diff main..new-feature
```

This shows the lines that changed — like a "spot the difference" puzzle between the two branches.

---

## Merging: bringing your idea into the main version

Once your new idea works and you love it, you **merge** it into `main`.

```bash
git checkout main            # stand on the branch you want to bring changes INTO
git merge new-feature        # pull the new-feature changes into main
```

Now `main` has your new work baked in! 🎂

---

## Pulling: getting the latest from GitHub

If someone else (or you, on another computer) added work to GitHub, you **pull** it down so your copy is up to date:

```bash
git pull
```

> **Push vs Pull:** *push* sends your work **up** to GitHub; *pull* brings the newest work **down** to you.

---

## Ignoring files with `.gitignore`

Some files should **never** be saved to Git — like giant auto-made folders (`node_modules`) or secret passwords. We list them in a special file called **`.gitignore`**, and Git pretends they don't exist.

**.gitignore** (a plain file):
```
node_modules/
secret-keys.txt
.DS_Store
```

> Think of `.gitignore` as a "**Do Not Pack**" list when you're packing a suitcase — some stuff just shouldn't come along. 🧳

---

## Your turn! Mini challenge 🧠

Put these steps in the right order to safely add a new feature:

- A. `git commit -m "Add scoreboard"`
- B. `git checkout -b scoreboard`
- C. `git push`
- D. `git add .`
- E. (edit your files)

<details>
<summary><b>Facilitator answer key</b></summary>

**B → E → D → A → C**

1. **B** — make and switch to a new branch
2. **E** — edit your files
3. **D** — stage the changes (`git add .`)
4. **A** — commit them with a message
5. **C** — push to GitHub

(Then later: `git checkout main` and `git merge scoreboard`.)

</details>

---

## The one-sentence summary

> A **branch** is a safe copy to experiment on — **commit** your changes, **push** them to GitHub, **merge** the good ones into `main`, **pull** to stay up to date, and use **`.gitignore`** to leave certain files out.
