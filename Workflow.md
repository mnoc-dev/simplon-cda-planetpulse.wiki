# Branch strategy

Here, our branch strategy to realize PlanetPulse.
It's a gitflow-like strategy.

**We have three fundamental branches (main, integration and develop):**

* The "main" branch : when a complete feature is considered finished (could be delivered in production).
* The"integration" branch : a test branch before the ready-state branch("main")

PR will be between "develop" and "integration".

* The "develop" branch : where we reassemble our code where we push often.

***
* Feature/slice branch : development of specific functionality

_(example : "feature/create-environmental-indicator")_
***
**PR Strategy :**
Reviewers: Every collaborators
Minimum 2 reviewers to valid a PR.
* The "slice/[micro-feature]" branch : common tasks-Pull request to Develop branch

_(example : "slice/micro-feature")_


<img width="748" height="663" alt="image" src="https://github.com/user-attachments/assets/fc0877e0-cf8e-4c2e-ae84-f49d0f541da7" />

# Folder arborescence

Project is divided into 3 main layers : front, back and database.

```text
simplon-cda-planetpulse/
├── front/
│   ├── index.html
│   ├── style.css
│   ├── main.js
│   ├── assets/
│   │    ├── images/
│   ├── pages/
│   │   ├── country-list.html
│   │   ├── indicators.html
│   │   ├── targets.html
│   │   ├── reports.html
│   │   └── notes.html
│   ├── utils/
│   └── components/
│       ├── AppComponent.js
│       ├── commons/
│       │   └── component.js
│       ├── targets/
│       │   ├── component1.js
│       │   └── component1.css
│       └── indicators/
│           ├── component1.js
│           └── component1.css
├── back/
│   └── src/main/java
│       └── co.simplon.planetpulse
│           ├── controllers
│           ├── dtos
│           │    ├── out
│           │    └── in
│           │      ├── TargetEdit.java
│           │      └──validators/                   
│           ├── entities
│           ├── exceptions
│           │    ├── GlobalControllerAdvice.java
│           │    └── ResourceNotFoundException.java
│           ├── repositories
│           ├── services
│           └── BackApplication.java
└── database/
    ├── tests/
    └── src/
        ├── dml/
        └── ddl/
```
