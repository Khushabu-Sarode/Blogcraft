📝 BlogCraft - A Professional Blogging Platform
BlogCraft is a secure and modern blogging platform inspired by Twitter/X, built with Java Spring Boot. It offers user authentication, admin control, and a clean dashboard for blog management.

🚀 Features
User Authentication & Authorization
Login/registration with role-based access (User/Admin)
Secure Spring Security implementation
Blog Management
Create, edit, delete, and save blog posts
Category and tag support
Rich text editor integration
Admin Dashboard
User management tools
Post moderation
System usage overview
Professional UI/UX
Modern, responsive layout
Dark/light mode toggle
Clean and intuitive design using Thymeleaf and Bootstrap

🛠️ Tech Stack
Backend: Spring Boot,Spring Data JPA, Spring Security
Frontend: Thymeleaf, Bootstrap 5, JavaScript
Database: MySQL
Build Tool: Maven
Java Version: Java 17+

⚙️ Setup Instructions
Prerequisites
Java 17 or later
Maven 3.6+
MySQL Server
Git

1. Clone the Repository
bash
Copy code
git clone https://github.com/YashBhatkar21/BlogCraft.git
cd BlogCraft

3. Configure MySQL Database
Create a new database and user:

sql
Copy code
CREATE DATABASE blogcraft_db;
CREATE USER 'blog_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON blogcraft_db.* TO 'blog_user'@'localhost';
Update application.properties:

properties
Copy code
spring.datasource.url=jdbc:mysql://localhost:3306/blogcraft_db
spring.datasource.username=blog_user
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

3. Build and Run
bash
Copy code
mvn clean install
mvn spring-boot:run

4. Access the App
Homepage: http://localhost:8080/
Login: http://localhost:8080/login
Register: http://localhost:8080/register

📁 Project Structure
csharp
Copy code
src/
├── controller/      # MVC Controllers
├── model/           # Entity classes
├── repository/      # JPA Repositories
├── service/         # Business Logic
├── config/          # Spring Configurations
└── resources/
    ├── templates/   # HTML templates (Thymeleaf)
    └── static/      # CSS, JS files
    
✅ Current Status
User login/register working
Blog CRUD functional
Role-based access working
Admin dashboard in progress
Responsive UI nearly complete

📌 Notes
This is an individual project.
Planned for use in professional/full-stack Java developer roles.
Optimizations and feature extensions will be continued based on feedback.
