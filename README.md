# SkillSwap — Student Skill Exchange Platform

A Java 17 + Spring Boot + MySQL application. Students can publish skills they can teach, discover skills, send learning requests, accept/decline incoming requests, and maintain a learner profile.

## Included features
- Responsive landing page, member registration and login (BCrypt password hashing).
- Skill marketplace with keyword search, category, level and learning mode.
- Skill exchange offers: list what you can teach and what you hope to learn in return.
- Learning requests with optional intro message; offer owners can accept or decline.
- Personal dashboard with contribution, community and request summaries.
- Editable learner profile: headline, location/campus, interests, offered skills and learning goals.
- MySQL persistence; schema tables are created/updated by Hibernate.
- Dockerfile and Render Blueprint (`render.yaml`) for deployment.

## Requirements
- JDK 17+
- Maven 3.9+ (or use the Maven wrapper supplied by your IDE)
- MySQL 8+

## Run locally
1. Create a MySQL database named `skillswap` (or let the JDBC URL create it if your MySQL user has permission).
2. Set environment variables, or use defaults:
   - `DB_URL=jdbc:mysql://localhost:3306/skillswap?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC`
   - `DB_USERNAME=root`
   - `DB_PASSWORD=your_mysql_password`
3. From this folder run: `mvn spring-boot:run`
4. Open `http://localhost:8080`, create an account, sign in.

In IntelliJ: Open the folder containing `pom.xml`, trust the project, wait for Maven import, then run `SkillSwapApplication`.

## Deploy on Render
This project includes `render.yaml` and a Dockerfile. Render runs the Java app in Docker. **You must provide a reachable MySQL database**; Render's Blueprint does not create a MySQL server for you.

1. Push the complete unzipped project folder to a GitHub repository (make sure `render.yaml` is at the repository root, alongside `pom.xml` and `Dockerfile`).
2. Create a MySQL 8 database with a provider that allows external connections (for example, a managed MySQL service). Copy its host, port, database name, username and password.
3. Build the JDBC URL in this format:
   `jdbc:mysql://HOST:PORT/DATABASE?useSSL=true&allowPublicKeyRetrieval=true&serverTimezone=UTC`
   Use the exact SSL options required by your database provider.
4. In Render, choose **New → Blueprint**, connect the GitHub repository and deploy. Render reads `render.yaml`.
5. In the Render service's Environment page, set `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` to the database credentials, then redeploy.
6. Wait for the service to become Live and open its `onrender.com` URL.

## Important deployment notes
- Do not commit database passwords to GitHub.
- The Render web service can deploy successfully only after the external MySQL database is reachable from Render.
- If your MySQL provider requires a CA certificate or a special SSL URL, follow that provider's connection instructions.
- Free hosting/database availability and sleep limits depend on the providers' current plans.
- This package is configured for MySQL, not PostgreSQL.

## Project structure
```
SkillSwap/
├── Dockerfile
├── render.yaml
├── pom.xml
└── src/main/
    ├── java/com/skillswap/
    │   ├── SkillSwapApplication.java
    │   ├── config/SecurityConfig.java
    │   ├── controller/WebController.java
    │   ├── model/
    │   ├── repo/
    │   └── service/
    └── resources/
        ├── application.properties
        ├── static/css/style.css
        └── templates/
```

## Troubleshooting
- `Blueprint file render.yaml not found`: verify `render.yaml` is committed at the root of the selected GitHub branch (usually `main`), not inside an extra nested folder.
- Database connection error: verify host/port/database/user/password, remote access permissions, SSL requirements and IP allowlisting.
- Port errors: the app reads Render's `PORT` environment variable automatically.
- Java version: Docker image uses Java 17.
