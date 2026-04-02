# Task Manager API

A full-stack Task Manager application built with Spring Boot and vanilla JavaScript.

## Features
- Create, read, update and delete tasks
- Set priority levels (Low, Medium, High)
- Set due dates with overdue detection
- Input validation with error messages
- Clean responsive UI

## Tech Stack
**Backend**
- Java 17
- Spring Boot 3.5
- Spring Data JPA
- H2 In-Memory Database
- Maven

**Frontend**
- HTML, CSS, JavaScript

## How to Run
1. Clone the repository
2. Open the project in IntelliJ IDEA
3. Run `TaskmanagerApplication.java`
4. Open your browser at `http://localhost:8080`

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/{id} | Get task by ID |
| POST | /api/tasks | Create a task |
| PUT | /api/tasks/{id} | Update a task |
| DELETE | /api/tasks/{id} | Delete a task |

## Author
thoddim