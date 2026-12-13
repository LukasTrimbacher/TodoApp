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

| Question   | Anwser |
| -------- | ------- |
| 1  | Working Directory: Das Arbeitsverzeichnis, in dem Dateien erstellt und bearbeitet werden. Staging Area: Ein Zwischenbereich, in dem Änderungen für den nächsten Commit vorgemerkt werden. Repository: Hier speichert Git die Commits und die Versionsgeschichte des Projekts. |
| 2 | Mit git add werden Änderungen für den nächsten Commit ausgewählt. Dadurch kann man kontrollieren, welche Dateien und Änderungen tatsächlich gespeichert werden. |
| 3 |  Eine eindeutige Commit-ID (Hash), den Autor, Datum und Uhrzeit, eine  commit-Nachricht, einen Verweis auf den  Vorgänger-Commit. |

### Scenario 2:

| Step   | Command/Action |
| -------- | ------- |
| 1  | add two chores to todo |
| 2 | git status -> todo was modified |
| 3 | git diff -> shows difference in changed file |
| 4 | git add todo.txt |
| 5 | git diff -> shows nothing/git diff --staged shows changed between previous commit and newly staged file |
| 6 | git commit |
| 7 | git log -> second commit also in history |

| Question   | Anwser |
| -------- | ------- |
| 1  | git diff zeigt Änderungen, die noch nicht vorgemerkt wurden. | 
| 2 | git diff --staged zeigt Änderungen, die bereits vorgemerkt wurden und beim nächsten Commit gespeichert werden. |
| 3 | Aussagekräftige Commit-Nachrichten helfen dabei, die Versionsgeschichte zu verstehen. Man erkennt dadurch schnell, welche Änderungen vorgenommen wurden und welchem Zweck sie dienten. |

### Scenario 3:

| Step   | Command/Action |
| -------- | ------- |
| 1 | git status -> shows todo got changed |
| 2 | git diff |
| 3 | git restore todo.txt -> todo got reverted to last commit |
| 4 | git status |
| 5 | change todo |
| 6 | git add todo.txt |
| 7 | git restore --staged todo.txt |

| Question   | Anwser |
| -------- | ------- |
| 1 | git restore: Verwirft nicht vorgemerkte Änderungen und stellt die Datei auf den Stand des letzten Commits zurück. git restore --staged: Entfernt die Datei aus der Staging Area, behält aber die Änderungen im Working Directory.
| 2 | Die nicht vorgemerkten Änderungen an dieser Datei gehen verloren. |

### Scenario 4:

| Step   | Command/Action |
| -------- | ------- |
| 1 | git branch name |
| 2 | git switch name |
| 3 | change todo |
| 4 | git add todo.txt |
| 5 | git commit |
| 6 | git switch |
| 7 | git log --oneline --graph --all |


| Question   | Anwser |
| -------- | ------- |
| 1 | Branches ermöglichen es, verschiedene Funktionen unabhängig voneinander zu entwickeln, ohne den Hauptbranch zu verändern. |
| 2 | Git passt die Dateien im Arbeitsverzeichnis an den jeweiligen Stand des ausgewählten Branches an. |
| 3 | Der Hauptbranch bleibt stabil, mehrere Funktionen können unabhängig entwickelt werden, Änderungen können separat getestet werden, Fehler lassen sich leichter eingrenzen, die Zusammenarbeit im Team wird erleichtert. |

### Scenario 5: 

| Step   | Command/Action |
| -------- | ------- |
| 1 | git merge branch-name |
| 2 | git log --graph --oneline --all |
| 3 | git branch -d feature-priorities |

| Question   | Anwser |
| -------- | ------- |
| 1 | Beim Merge werden die Änderungen eines Branches in einen anderen Branch integriert. |
| 2 | Ein Fast-Forward-Merge findet statt, wenn der Zielbranch keine eigenen neuen Commits seit der Abzweigung erhalten hat. |
| 3 | Wenn die Änderungen erfolgreich in den Hauptbranch übernommen wurden, wird der Feature-Branch häufig nicht mehr benötigt. |

### Scenario 6:

| Step   | Command/Action |
| -------- | ------- |
| 1 | git branch |
| 2 | git switch |
| 3 | change readme |
| 4/5 | git add/git commit |
| 6 | git switch |
| 7 | change readme |
| 8/9 | git add/git commit |
| 10 | git merge -> conflict |
| 11 | removed branch header |
| 12/13 | git add / git commit |
| 14 | merge conflict resolved |

| Question   | Anwser |
| -------- | ------- |
| 1 | Ein Merge-Konflikt entsteht, wenn Git Änderungen aus verschiedenen Branches nicht automatisch zusammenführen kann. |
| 2 | <<<<<<< HEAD ======= >>>>>>> Branchname
| 3 | Man öffnet die betroffene Datei, entscheidet, welche Änderungen übernommen werden sollen, und entfernt die Konfliktmarkierungen. |

### Scenario 7:

