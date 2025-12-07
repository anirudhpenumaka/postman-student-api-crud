# 📘 Student API – Postman CRUD Automation  
A complete Postman-based API testing project that performs full CRUD (Create, Read, Update, Delete) operations on the **FakeStore Book API**.  
This project simulates a Student API CRUD workflow using Books as entities.

---

## 🚀 Project Overview
This collection demonstrates API automation skills using Postman, covering:

- GET all books  
- POST create a new book  
- GET a single book using saved ID  
- PUT update complete book details  
- DELETE a book  
- Dynamic variables & Postman environment  
- Assertions using Postman test scripts  
- Error-handling for inconsistent API behavior (200, 201, 404)

Perfect for interview preparation and showcasing API testing knowledge.

---

## 🛠 Base URL
https://fakerestapi.azurewebsites.net/api/v1

##Project Folder
postman-student-api-crud/
│── GET All Books
│── POST Create Book
│── GET Single Book
│── PUT Update Book
│── DELETE Book
│── Environment.json
│── README.md
│── Test-Cases.md


---

## 🌍 Environment Variables
| Variable | Value |
|---------|--------|
| `baseUrl` | https://fakerestapi.azurewebsites.net/api/v1 |
| `bookId` | Added dynamically after POST |

---

## 📑 API Workflow

### 1️⃣ GET All Books
Retrieves a list of all books and validates:
- Status code = 200
- Response is an array
- At least 100 books exist

---

### 2️⃣ POST Create Book
Creates a new book:

```json
{
  "id": 999,
  "title": "Automation Book",
  "description": "Created using Postman",
  "pageCount": 250,
  "excerpt": "API Testing",
  "publishDate": "2025-01-01T08:00:00Z"
}
