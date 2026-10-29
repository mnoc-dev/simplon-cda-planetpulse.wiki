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

## Folders and files:

### Front 

**Kebab case**
- folders
- html
- css

**Pascal case**
- Javascript files

### Database
Scripts are organized in a 'database' folder, divided into two subfolders:

**1. src :**
Contains SQL scripts for to define or modify database schemas.

**ddl:**
- Example: script-name.ddl.sql

**dml:**
- Example: script-name.dml.sql

**2. test : only for local testing**
Constains SQL script for local testing and must not be committed

### Back

Project follows java naming conventions for java files :

**Reverse domain name**
- packages

Examples com.maps.google

**Pascal case**
- classes

Classes are suffixed by package name (except for classes inside entity and dto packages)

Example : IndicatorController, TargetServices, Note, CountryView.

**CamelCase**
- Methods, variables

Examples : getYear(), isValid

**Upper snake case**
- Constants

Example : BASE_URL