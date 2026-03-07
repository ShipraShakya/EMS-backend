# Employee Management System (Spring Boot)

A RESTful Employee Management System built using Spring Boot that performs basic CRUD operations.
This project demonstrates clean backend architecture using Controller → Service → Repository layers with JPA integration.

---

## 📌 Features

* Create Employee
* Fetch All Employees
* Fetch Employee by ID
* Update Employee
* Delete Employee
* Database integration using Spring Data JPA

---

## 🛠️ Tech Stack

* Java 17+
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL / H2
* Maven

---

## 📂 Project Structure

```
employee-management-system
│
├── controller
│     └── EmployeeController.java
│
├── service
│     ├── EmployeeService.java
│     └── EmployeeServiceImpl.java
│
├── repository
│     └── EmployeeRepository.java
│
├── entity
│     └── Employee.java
│
└── EmployeeManagementApplication.java
```

---

## ⚙️ API Endpoints

| Method | Endpoint            | Description         |
| ------ | ------------------- | ------------------- |
| POST   | /api/employees      | Create new employee |
| GET    | /api/employees      | Get all employees   |
| GET    | /api/employees/{id} | Get employee by ID  |
| PUT    | /api/employees/{id} | Update employee     |
| DELETE | /api/employees/{id} | Delete employee     |

---

## 🗄️ Sample Request Body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "department": "Engineering",
  "salary": 50000
}
```

---

## 🏃 How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/employee-management-system.git
```

2. Navigate to project folder:

```
cd employee-management-system
```

3. Run the application:

```
mvn spring-boot:run
```

Application runs at:

```
http://localhost:8080
```

---

## 🔮 Future Improvements

* Add Validation (`@Valid`)
* Global Exception Handling
* Pagination & Sorting
* Spring Security with JWT
* Swagger Documentation
* Docker Deployment

---

## 👩‍💻 Author

Spring Boot CRUD backend project for learning and demonstrating REST API development.

---

⭐ Star this repo if you found it useful!
