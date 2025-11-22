# Page 13 – Merge & Conflicts

## Merging
Combine changes from another branch:
git merge branch_name

 

Types:
- Fast-forward: just moves pointer (no new commit)
- Three-way (ORT): creates new merge commit

Merge Conflicts:
- Happen when two branches edit the same part of the same file
Conflict markers:
<<<<<<< HEAD
your changes
other branch changes

branch_name

 
To fix:
- Edit the file, choose which code to keep
- Remove markers
- Stage and commit