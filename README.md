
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
| 3 | git add / git commit |
| 4 | git switch |
| 5 | git add / git commit |
| 6 | git merge -> conflict |
| 7 | resolve conlfict in readme |
| 8 | git add / git commit |

| Question   | Anwser |
| -------- | ------- |
| 1 | Ein Merge-Konflikt entsteht, wenn Git Änderungen aus verschiedenen Branches nicht automatisch zusammenführen kann. |
| 2 | <<<<<<< HEAD ======= >>>>>>> branchname | 
| 3 | Man öffnet die betroffene Datei, entscheidet, welche Änderungen übernommen werden sollen, und entfernt die Konfliktmarkierungen. |

### Scenario 7:

| Step   | Command/Action |
| -------- | ------- |
| 1 | change todo |
| 2/3 | git add /git commit |
| 4 | git revert HEAD |

| Question   | Anwser |
| -------- | ------- |
| 1 | git revert erstellt einen neuen Commit, der die Änderungen eines früheren Commits rückgängig macht. |
| 2 |Git bewahrt dadurch die vollständige Versionsgeschichte. Man kann nachvollziehen, wann eine Änderung vorgenommen und wann sie wieder rückgängig gemacht wurde. |
| 3 | git revert: Macht Änderungen durch einen neuen Commit rückgängig. Die Historie bleibt erhalten. git reset: Verschiebt den aktuellen Branch-Zeiger auf einen früheren Commit. Je nach Option können dabei Commits aus der aktuellen Branch-Historie entfernt und Änderungen im Arbeitsverzeichnis oder in der Staging Area beeinflusst werden. |

### Scenario 8:

| Step   | Command/Action |
| -------- | ------- |
| 1 | chnage todo |
| 2 | git stash |
| 3/4 | git switch |
| 5 | git stash pop |

| Question   | Anwser |
| -------- | ------- |
| 1 | git stash speichert vorübergehend nicht committete Änderungen. |
| 2 | Stashing ist sinnvoll, wenn man eine Arbeit unterbrechen muss, beispielsweise um einen dringenden Fehler in einem anderen Branch zu beheben, ohne die aktuelle Arbeit bereits committen zu müssen. | 
| 3 | git stash apply: Stellt die gespeicherten Änderungen wieder her, behält den Stash-Eintrag aber in der Liste. git stash pop: Stellt die Änderungen wieder her und entfernt den Stash-Eintrag bei erfolgreicher Anwendung. |

### Scenario 9: 

| Step   | Command/Action |
| -------- | ------- |
| 1 | create repo |
| 2 | git remote add origin |
| 3 | git push -u origin |
| 4 | change on git web |
| 5 | git fetch |
| 6 | git pull | 
| 7 | git add/git commit/ git push |

| Question   | Anwser |
| -------- | ------- |
| 1 | Lokales Repository: Befindet sich auf dem eigenen Computer und enthält die lokale Versionsgeschichte. Remote-Repository: Befindet sich auf einem Server, beispielsweise GitHub oder GitLab, und ermöglicht den Austausch von Änderungen mit anderen Entwicklern. | 
| 2 | git fetch: Lädt neue Informationen und Commits aus dem Remote-Repository herunter, ohne den aktuellen Branch automatisch zu integrieren. git pull: Lädt Änderungen herunter und integriert sie anschließend in den aktuellen Branch.| 
| 3 | git push überträgt lokale Commits auf das Remote-Repository. |

### Scenario 10:

| Step   | Command/Action |
| -------- | ------- |
| 1 | git clone |
| 2 | git branch | 
| 3 | git switch | 
| 4 | git add / git commit / git push |
| 5 | git switch |
| 6 | git fetch / git pull |

| Question   | Anwser |
| -------- | ------- |
| 1 | Mehrere Entwickler können unabhängig voneinander auf verschiedenen Branches arbeiten. |
| 2 | Pull Requests beziehungsweise Merge Requests ermöglichen es, Änderungen vor dem Zusammenführen zu überprüfen. | 
| 3 | Der Hauptbranch sollte stabil bleiben, weil er die gemeinsame und möglichst fehlerfreie Projektversion darstellt. Neue Funktionen werden zunächst in separaten Branches entwickelt und getestet. Erst nach erfolgreicher Überprüfung werden sie integriert. |