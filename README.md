# Student Result Management System

The **Student Result Management System** is a web-based application designed to streamline the management and display of student results. It allows administrators to add and manage student data, while students can easily view their academic performance.

---

## Explore the application

Administrators can [add students](src/main/webapp/views/addNewStudent.jsp) and [enter results](src/main/webapp/views/insertNewResult.jsp). Students can [view their results](src/main/webapp/views/studentHome.jsp).

The [web application](src/main/webapp/) contains the JSP views and [deployment descriptor](src/main/webapp/WEB-INF/web.xml). The [connection provider](src/main/java/com/ashish/ConnectionProvider.java) connects the app to MySQL.

## Prerequisites

Ensure the following software is installed:
- **Java Development Kit (JDK)** 8 or higher
- **MySQL Server** for the database
- **Apache Tomcat Server** for deployment
- **Eclipse IDE** (optional but recommended for development)

---

## Setup Instructions

### 1. Clone the repository:
```bash
git clone https://github.com/AshishBytes/StudentResultManagementSystem.git
cd StudentResultManagementSystem
```

### 2. Import the project into Eclipse:
- Go to `File > Import`.
- Select **Existing Projects into Workspace**.
- Browse and select the project directory.

Alternatively, you can import the `StudentResultManagementSystem.war` file directly into Eclipse for deployment or further development.


### 3. Configure the Database:
- Review the [database script](src/main/webapp/db.sql). From the project root, replace `YOUR_MYSQL_USER` with your local username and run in Bash:
  ```bash
  mysql -u YOUR_MYSQL_USER -p < src/main/webapp/db.sql
  ```
- Configure the [database connection](src/main/java/com/ashish/ConnectionProvider.java) for an isolated local database. Keep personal data and credentials out of commits.

### 4. Run locally

Add the project to a local Apache Tomcat 9 server in Eclipse and start it. Check the configured context path if [the default URL](http://localhost:8080/StudentResultManagementSystem/) does not load. The project includes MySQL Connector/J under `src/main/webapp/WEB-INF/lib`.

Use synthetic records for testing. Review authentication and database configuration before exposing a deployment to other users.

## Screenshots

[Home](github_assets/home.png) · [Dashboard](github_assets/admin-dashboard.png) · [Add student](github_assets/add-new-student.png) · [Enter results](github_assets/insert-new-result.png) · [Student view](github_assets/student-login.png)

## Author

[Ashish Singh](https://github.com/AshishBytes)
