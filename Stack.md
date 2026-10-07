# Technology Stack and Tools

PlanetPulse is a web application for tracking environmental indicators by country.

## Frontend

| Technology | Version | Purpose |
|---|---|---|
| HTML and CSS | Web standards | Page structure and styling |
| Native JavaScript | ES modules | Interface behaviour and API calls |
| Web Components | Browser-native APIs | Reusable UI components |
| Bootstrap | 5.3.8 | Responsive layouts and UI components |
| Bootstrap Icons | 1.13.1 | Interface icons |
| Google Fonts | Hosted service | Web typography |

The frontend follows a hybrid MPA/CSR approach:
- Separate pages provide navigation.
- JavaScript dynamically renders content within each page.

The user interface is in English.

## Backend

| Technology | Reference version | Purpose |
|---|---|---|
| Java | 25 LTS | Backend development |
| Spring Boot | 4.1.1 — stable release | REST API and application configuration |
| Maven | 3.10.0 — stable release | Dependencies, builds, and tests |

Required Spring Boot starters are added according to each feature's needs.

## Database

| Technology | Version | Purpose |
|---|---|---|
| PostgreSQL | 18.6 | Relational data storage |
| SQL scripts | Versioned in Git | Database setup and schema changes |
| Looping | Team-installed version | Conceptual and logical data modelling |

## Design and Collaboration Tools

| Tool | Purpose | Selection |
|---|---|---|
| Excalidraw | Zoning and wireframes | Team choice |
| Looping | Database modelling | Required |
| Git and GitHub | Version control and code reviews | Required |
| GitHub Projects | Issues, estimates, and task tracking | Required |
| GitHub Wiki | Shared project documentation | Required |
| Postman | API testing with collections and variables | Required |

All team members use Excalidraw for zoning and wireframes.
Developers may choose their IDE.

## Deployment

The application is deployed to a VPS used as the staging environment.

- Deployment uses Bash scripts executed manually.
- Database setup uses SQL scripts.
- Passwords, API keys, and other credentials are never committed to Git.

## Version Management

The versions listed above are setup references, not confirmation
of the versions currently installed.

The team records and maintains the exact versions used in the
repository configuration and this wiki.

Java uses an LTS release. Other dependencies follow their own
release and support policies.