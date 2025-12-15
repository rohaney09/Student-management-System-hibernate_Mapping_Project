# 🎓 Student Management System

### Built using Java, Hibernate ORM & MySQL

A **Student Management System** developed using **Core Java and Hibernate ORM** to demonstrate **Hibernate Mapping concepts** such as **One-to-One, One-to-Many, and Many-to-Many** relationships.
This project follows a **layered architecture** with clear separation between **Entity, DAO, and Configuration**.

---

## 🚀 Project Objective

The main goal of this project is to:

* Understand **Hibernate ORM**
* Implement **Hibernate mapping annotations**
* Perform **CRUD operations**
* Learn **fetch types & cascade types**
* Build a **real-time student database system**

---

## 🛠️ Technologies Used

* **Java (JDK 8+)**
* **Hibernate ORM**
* **MySQL**
* **Maven**
* **IntelliJ IDEA**
* **JPA Annotations**

---

## 📂 Project Structure

```
hibernate_Mapping_Project
│
├── src/main/java
│   └── org.example
│       ├── dao
│       │   ├── mySessionFactory.java
│       │   └── OneToOneDAO.java
│       │
│       ├── entity
│       │   ├── Student.java
│       │   ├── AdharCard.java
│       │   ├── Course.java
│       │   └── Project.java
│       │
│       └── App.java
│
├── src/main/resources
│   └── hibernate.cfg.xml
│
├── pom.xml
└── README.md
```

---

## 🖼️ Project Folder View

> IntelliJ IDEA project structure

![Project Structure](./images/project-structure.png)

> *(Place the image inside an `images` folder and update the path if needed)*

---

## 🧩 Entity Relationships (Hibernate Mapping)

### 🔹 1. Student ↔ AdharCard (One-to-One)

* Each student has **one unique Adhar Card**
* Implemented using `@OneToOne`

```java
@OneToOne(cascade = CascadeType.ALL)
@JoinColumn(name = "adhar_id")
private AdharCard adharCard;
```

---

### 🔹 2. Student ↔ Course (Many-to-Many)

* One student can enroll in **multiple courses**
* One course can have **multiple students**

```java
@ManyToMany(cascade = CascadeType.ALL, fetch = FetchType.LAZY)
private List<Course> course;
```

---

### 🔹 3. Student ↔ Project (Many-to-Many)

* Students can work on **multiple projects**
* Projects can have **multiple students**

```java
@ManyToMany(mappedBy = "student")
private List<Student> students;
```

---

## 🔁 Fetch Types Used

| Fetch Type | Description                   |
| ---------- | ----------------------------- |
| `LAZY`     | Data loads only when required |
| `EAGER`    | Data loads immediately        |

✔ Default:

* `@OneToMany` → LAZY
* `@ManyToOne` → EAGER

---

## 🔗 Cascade Types Used

| Cascade Type | Purpose                  |
| ------------ | ------------------------ |
| `ALL`        | Applies all operations   |
| `PERSIST`    | Save child automatically |
| `MERGE`      | Update child             |
| `REMOVE`     | Delete child             |
| `REFRESH`    | Sync with DB             |

Example:

```java
cascade = CascadeType.ALL
```

---

## 🧠 DAO Layer (Data Access Object)

### 🔹 mySessionFactory.java

* Creates **Hibernate SessionFactory**
* Reads configuration from `hibernate.cfg.xml`

### 🔹 OneToOneDAO.java

* Contains **CRUD operations**
* Handles Hibernate sessions & transactions

---

## ⚙️ Hibernate Configuration

### `hibernate.cfg.xml`

* Database connection
* Dialect
* Entity mappings

```xml
<property name="hibernate.hbm2ddl.auto">update</property>
<property name="hibernate.show_sql">true</property>
```

---

## ▶️ How to Run the Project

1. Clone the repository
2. Configure MySQL database
3. Update `hibernate.cfg.xml`
4. Run `App.java`
5. Check output in console & database

---

## ✅ Features

✔ Student Registration
✔ Course Enrollment
✔ Project Allocation
✔ Adhar Card Mapping
✔ Hibernate ORM CRUD
✔ Clean Architecture

---

## 🎯 Learning Outcomes

* Deep understanding of **Hibernate Mapping**
* Practical use of **JPA annotations**
* Knowledge of **ORM lifecycle**
* Real-time **database interaction**

---

## 📌 Future Enhancements

* Add **Spring Boot**
* REST APIs
* UI using React
* Pagination & Validation

---

## 👨‍💻 Author

**Rohan Paul**
BCA Graduate | Java & Hibernate Developer

---

## ⭐ If you like this project, give it a star!
