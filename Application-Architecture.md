# Layered Architecture
This project using layered architecture contains three layers: Repository, Service, and Handler (API Handler)

![image](https://github.com/user-attachments/assets/d27f32f4-a85a-4f64-8aab-d60fde12aa17)

## Repository
This layer directly relates to data manipulation in the database, including database logic such as batch queries. This project’s repository is as general as possible and only contains basic logic for the Create-Update-Read-Delete (CRUD) operation. This logic will be combined in the Service Layer as the main logic of the application. This layer is a direct adapter to external dependencies such as databases. This layer should easily be changed when migration between external dependencies needs to be done. In this project, the repository layer is coupled to PostgreSQL.

## Service
This layer contains the main application logic, including managing reservations, showtimes, etc. It must be as agnostic as possible to external dependencies because the business logic should remain the same as whatever framework or database the application uses.

## Handler
This layer handles user input from the application programming interface (API). This layer can be adapted to restful-API frameworks such as echo, gin, or go-chi, and it can also be another API such as gRPC or Message Broker. This layer should also be easily changed when API migration needs to be done. In this project, the handler layer uses [echo](https://echo.labstack.com/)

# Transaction
Multiple writes into the database in one business flow require transactions to maintain ACID (Atomicity, Consistency, Isolation, Durability) properties. Series operation of data modification should treated as one, either, or none operation should succeed. In a layered architecture, There are several ways to implement a transaction; it can be put in a repository, service, or handler.

**Transaction inside the repository layer**

There is an advantage to keeping external dependencies and their libraries in the repository, but this limits our option to use multiple repositories simultaneously in one business flow. Since I want the repository in this project to be as simple as possible and only cover the basic CRUD operation, this is not a suitable choice.

**Transaction inside the service layer**

While this option allows us to use multiple repositories simultaneously, this approach still presents difficulties when we want to break a function into smaller parts and find a way to handle nested transactions. This will happen sooner or later when there is a large business flow, and a refactor is needed. Besides that, bringing technical detail into the service layer is also not good.

**Transaction inside the handler layer**

The handler layer should be kept simple and only responsible for receiving user inputs; this prevents the need for a reusable handler. Putting the transaction layer inside the handler means we don’t need to consider the nested transactions. However, the drawback is the need to pass transaction objects from the handler to the service and finally to the repository layer. This project is using this approach.

## Transaction Provider

![image](https://github.com/user-attachments/assets/d06a9c0f-5166-47db-b15f-fe47499ac854)


By using a transaction provider, we can hide the passing transaction Object from handler -> service -> repository by creating a new instance of repository and service in each handler. 

```go
type TransactionProvider struct {
	config *Config
	db     *pgxpool.Pool
}

func (t *TransactionProvider) Transact(ctx context.Context, fn func(service *ServiceRegistry) error) error {
	return runInTx(ctx, t.db, func(tx pgx.Tx) error {
		repository := NewRepositoryRegistry(tx)
		service := NewService(t.config, repository)
		return fn(service)
	})
}
```
## Transaction Implementation Reference

https://threedots.tech/post/database-transactions-in-go

https://youtu.be/aRsea6FFAyA?si=5ZzQm9-b7xsX1XCb

https://github.com/dipeshhkc/Golang-Gorm-MultiLayer-DB-Transaction

# The Flat Folder Structure

This project uses a flat structure. The main reason is that I don’t want to think too much about it (it’s a side project in my spare time); the project scope is also quite simple, and this structure also satisfies the current requirements of the project. 

If you have a different idea and want to separate this project into several packages, you can easily do that by creating a folder for each file using the prefix name, e.g., `api_,` `service_,` `util_,` `repository_,`

## Flat folder Structure References

https://go.dev/doc/modules/layout

https://www.calhoun.io/flat-application-structure/

https://blog.logrocket.com/flat-structure-vs-layered-architecture-structuring-your-go-app/

