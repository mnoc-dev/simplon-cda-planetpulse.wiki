## Git naming conventions:
### Branch:
- in lower case
- slash as a delimiter between feature and issue
- hyphen as a word's delimiter

example : git branch "feature/import-countries"

### Commit:
- in lower case
- hyphen as a delimiter
- issue's number prefixed by '#'

**authorized keywords(new words can be added along the project) :**
 - feat: add a new functionality
 - add: button for validation
 - fix: debug
 - refactor: modify an existing functionality
 - style: only for visual effect not affecting semantic parts of the code
 - docs: create or update documentation
 - test: add or modification tests

example : git commit  -m  "#16 build: corean heart"

## Folders and files

**Kebab case**
- Front folders
- html
- css

**Pascal case**
- Javascript files

## Database file conventions
we split our scripts in a 2-subfolders tree called "database" :


### 1.src : directories "ddl" and "dml"

**ddl:**

- script-name.ddl.sql

**dml:**

- script-name.dml.sql

### 2.test : only local