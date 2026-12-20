# Bookstore API

A small REST API for managing a book catalog, written in Kotlin with Spring Boot. Books are stored in PostgreSQL, and single-book lookups are cached in memory with Caffeine.

**Stack:** Kotlin, Spring Boot 3.1, Spring Data JPA, PostgreSQL, Caffeine, Gradle, JUnit 5, ktlint

## API

| Method | Path | What it does |
|---|---|---|
| `GET` | `/books` | List all books |
| `GET` | `/books/{id}` | Get one book (cached) |
| `POST` | `/books` | Add a book |
| `DELETE` | `/books/{id}` | Delete a book and evict it from the cache |
| `POST` | `/books/search/title` | Find books by title, body `{"title": "..."}` |
| `POST` | `/books/search/author` | Find books by author, body `{"author": "..."}` |

A book has a `title` and `author` (both required, 2 to 100 characters), plus an optional `description` and `publishedYear`.

## Running it locally

Requirements: JDK 17, Docker.

```bash
# 1. Start PostgreSQL with the schema and five sample books
cd docker && docker compose up -d && cd ..

# 2. Run the API on http://localhost:8080
./gradlew bootRun
```

## Tests

```bash
./gradlew test
```
