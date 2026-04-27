# 🚀 Expense Tracker API (Spring Boot)

## 📌 Overview
This is a backend REST API application built using Java and Spring Boot to manage daily expenses.

It allows users to perform CRUD operations and demonstrates real-world backend architecture using layered design.

---

## 🛠 Tech Stack
- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven
- Postman

---

## ✨ Features
- Add new expense
- View all expenses
- Layered architecture (Controller-Service-Repository)

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|---------|------------|
| POST   | /expenses        | Create expense |
| GET    | /expenses        | Get all expenses |
| GET    | /expenses/{id}   | Get expense by ID |


---

## 📷 Screenshots

### Create Expense
![Create](screenshots/create.png)

### Get Expenses
![Get](screenshots/get.png)

---

## 📬 Postman Collection
Download and import:
👉 postman/expense-tracker.json

---

## ⚙️ How to Run

1. Clone the repo  
2. Configure MySQL in `application.properties`  
3. Run the Spring Boot application  
4. Use Postman to test APIs  

---

## 📂 Project Structure

- Controller → Handles HTTP requests  
- Service → Business logic  
- Repository → Database operations  

---

## 👨‍💻 Author
B. Umesh  
Java Backend Developer
