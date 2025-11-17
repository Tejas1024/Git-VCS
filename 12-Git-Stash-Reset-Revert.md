# Page 12 – Git Stash, Reset, Revert

## Stash
- Temporarily save work without committing
git stash
git stash pop

text

## Reset
- Undo commits (removes from history)
Flags:
- --soft: keep changes staged
- --mixed: keep changes in working directory (default)
- --hard: delete changes permanently

## Revert
- Safely undo a commit by creating a new opposite commit
git revert <commit_id>

text

Summary:
- stash: save work temporarily
- reset: remove/undo commits in history
- revert: undo commit, preserve history