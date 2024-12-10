# Description
This project is a reservation management system project for watching movies. This system can be used by cinemas to manage with the ability where users can make seat reservations on a movie’s showtime.

This is the implementation of the project challenge in the [roadmap.sh](https://roadmap.sh/projects/movie-reservation-system)

# Core Features
- Manage data genres, movies, rooms, and showtimes.
- Reserve a seat to watch a movie.

# Getting started
## Prerequisite 
- [Go](https://go.dev/) programming language.
- [Docker](https://www.docker.com/) for running external dependencies (PostgreSQL) and integration tests.
- [goose](https://github.com/pressly/goose) for migrations.
- [swag](https://github.com/swaggo/swag) for swagger API docs generation.

## Run 
```sh
# run docker dependencies
docker compose up -d

# run application
go run .
```

## Test
```sh
go test ./... -v
```
