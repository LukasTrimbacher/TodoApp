# TodoApp UE SE
### This is a Git-Repo for the 4th assignement in Softwareengineering. It is used to learn git basics and the different scenarios get documented in this readme.

### Scenario 1:

 Step   | Command/Action |
| -------- | ------- |
| 1  | mkdir TodoApp    |
| 2 | git init     |
| 3    | create README.md    |
| 4 | create todo.txt with 3 todos|
| 5 | git status -> readme and todo are untracked|
| 6 | git add . -> adds both files to the staging area |
| 7 | git commit |
| 8 | git log ->shows my last commit in history now|

### Scenario 2:

 Step   | Command/Action |
| -------- | ------- |
| 1  | add two chores to todo |
| 2 | git status -> todo was modified |
| 3 | git diff -> shows difference in changed file |
| 4 | git add todo.txt |
| 5 | git diff -> shows nothing/git diff --staged shows changed between previous commit and newly staged file |
| 6 | git commit |
| 7 | git log -> second commit also in history |

### Scenario 3: