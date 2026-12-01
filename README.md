# Sakila Vue and Spring Boot

A Spring Boot REST API over the Sakila film database, with a small Vue front end.

## Structure

```
Sakila API/
├── src/main/java/comp74/sakila/
│   ├── controllers/MainController.java   # REST endpoints
│   └── model/
│       ├── entities/                     # Actor, Film
│       └── repos/                        # ActorRepo, FilmRepo
├── client/                               # Vue front end (index.html, js, css)
└── design/sakila-design.puml             # PlantUML design diagram
```

## Run it

1. Set up the Sakila database and put its connection details in `Sakila API/src/main/resources/application.properties`.
2. Start the API from the `Sakila API` folder:
   ```bash
   ./mvnw spring-boot:run
   ```
3. Open `Sakila API/client/index.html` in a browser.
