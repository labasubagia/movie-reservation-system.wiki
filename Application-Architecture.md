# Layered Architecture
This project using layered architecture contains three layers: Repository, Service and Handler (API Handler)

![image](https://github.com/user-attachments/assets/d27f32f4-a85a-4f64-8aab-d60fde12aa17)

## Repository
This layer directly relates to data manipulation in the database, including database logic such as batch queries. This project’s repository is as general as possible and only contains basic logic for the Create-Update-Read-Delete (CRUD) operation. This logic will be combined in the Service Layer as the main logic of the application. This layer is a direct adapter to external dependencies such as databases. This layer should easily be changed when migration between external dependencies needs to be done. In this project, the repository layer is coupled to PostgreSQL.

## Service
This layer is the place to put the main application logic, including managing reservations, showtimes, etc. This layer must be as agnostic to any external dependencies as possible because the business logic should still be the same as whatever framework or database the application uses.

## Handler
This layer handles user input from the application programming interface (API). This layer can be adapted to restful-API frameworks such as echo, gin, or go-chi, and it can also be another API such as gRPC or Message Broker. This layer should also be easily changed when API migration needs to be done. In this project, the handler layer uses [echo](https://echo.labstack.com/)