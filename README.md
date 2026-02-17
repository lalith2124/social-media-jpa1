# 📱 Social Media Application (Spring Boot + JPA)

A simple Spring Boot application demonstrating advanced JPA entity relationships including:

- One-to-One
- One-to-Many
- Many-to-Many
- Cascade Operations
- Fetch Types
- Bidirectional Mapping
- REST APIs

---

## 🚀 Tech Stack

- Java 17+
- Spring Boot
- Spring Data JPA
- Hibernate
- Lombok
- H2 / MySQL (configurable)
- Maven

---

## 📌 Project Structure

com.social.media

│

├── controllers

│ └── SocialController

│

├── models

│ ├── SocialUser

│ ├── SocialProfile

│ ├── Post

│ └── SocialGroup

│

├── repositories

│ ├── SocialUserRepository

│ ├── SocialProfileRepository

│ ├── PostRepository

│ └── SocialGroupRepository

│

├── services

│ └── SocialService

│

└── DataInitializer


---

## 🧩 Entity Relationships

### 👤 SocialUser
- OneToOne → SocialProfile
- OneToMany → Post
- ManyToMany → SocialGroup

### 📝 Post
- ManyToOne → SocialUser

### 🏷 SocialGroup
- ManyToMany → SocialUser (mappedBy)

### 📄 SocialProfile
- OneToOne → SocialUser

---

## 🔗 Relationship Diagram (Logical View)
SocialUser
| 1
|------ 1 SocialProfile
|
|------ * Post
|
|------ * SocialGroup (Many-to-Many)


---

## 🔄 Cascade & Fetch Strategies

### SocialUser

- OneToOne:


cascade = {REMOVE, PERSIST, MERGE}

- OneToMany:


cascade = {PERSIST, MERGE}

- ManyToMany:


fetch = LAZY


---

## 🌱 Data Initialization

`DataInitializer` uses `CommandLineRunner` to:

- Create users
- Create groups
- Assign users to groups
- Create posts
- Create profiles
- Persist relationships

This runs automatically on application startup.

---

## 📡 REST API Endpoints

### 🔹 Get All Users



GET /social/users


### 🔹 Create User


POST /social/users

### 🔹Update user


DELETE /social/users/{userId}

### 🔹 Delete user

---

⚠️ Important Notes

- @JsonIgnore is used to prevent infinite recursion in bidirectional mappings.

- hashCode() overridden using only id to avoid JPA collection issues.

- Bidirectional mapping is handled manually in setter methods.

---

🧠 Concepts Demonstrated

-Bidirectional Relationships

-Join Tables

-Lazy vs Eager Fetch

-Cascade Types

-Hibernate Entity Lifecycle

-CommandLineRunner

Layered Architecture (Controller → Service → Repository)

---

▶️ How to Run

mvn clean install

mvn spring-boot:run

---


📌 Future Improvements

- Add DTO layer

- Add Global Exception Handling

- Add Validation (@Valid)

- Add Pagination & Sorting

- Add Swagger Documentation

- Add Authentication (Spring Security)
