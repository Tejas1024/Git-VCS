# Page 14 – Undoing Changes: Checkout, Reset, Revert, Stash

## 1. Checkout
- Undo changes in working directory (before git add):
git checkout filename
git checkout .

 

## 2. Reset
- Undo staged changes:
git reset
git reset filename
git restore --staged filename

 
Flags:
- --soft: undoes commits (moves changes to staging)
- --mixed: undoes commits (moves changes to working directory, default)
- --hard: undoes commits and deletes changes (dangerous)

## 3. Revert
- Undo changes from a commit without removing it from history:
git revert commitID

 

## 4. Stash
- Save changes in a temporary stash:
git stash
git stash pop
git stash apply


### Reset vs Revert Summary Table

| Command                  | What it Undoes                    | Where Changes Go      | Safe?    |
|--------------------------|-----------------------------------|----------------------|----------|
| git reset --soft <id>    | Commits only                      | Staging Area         | Moderate |
| git reset --mixed <id>   | Commits + staging area            | Working Directory    | Moderate |
| git reset --hard <id>    | Commits + staging + working dir   | Deleted              | Risky    |
| git revert <id>          | Commits (keeps history)           | New commit (undoes)  | Safe     |
| git stash                | Uncommitted changes               | Stash area           | Safe     |
