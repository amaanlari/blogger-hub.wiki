# Blogger Hub Project Wiki

Welcome to Blogger Hub! This project is a Spring Boot-based blogging platform with MongoDB, Redis, Gmail SMTP, and Cloudinary integration. This guide will help you set up the project and contribute effectively.



## Project Setup Guide

### Prerequisites

- **Java 21 or higher**
- **MongoDB** (Local, cloud instance, or Docker container)
- **Redis** (Local, cloud instance, or Docker container)
- **Cloudinary Account** (For image storage)
- **Gmail Account** (For SMTP services)
- **Maven** (For dependency management)
- **IntelliJ IDEA (preferred)** or **VS Code**
- **Google Java Format**

---

### Fork and Clone the Repository

1. Fork the repository to your GitHub account.
2. Clone your forked repository locally:
   ```bash
   git clone https://github.com/<your-username>/blogger-hub.git
   cd blogger-hub
   ```
3. Add the original repository as an upstream remote:
   ```bash
   git remote add upstream https://github.com/amaanlari/blogger-hub.git
   ```
4. Verify the remote setup:
   ```bash
   git remote -v
   ```

This ensures you can fetch the latest changes from the main repository while working on your fork.

### Configure Environment Variables

We use Spring Boot Profiles for environment variables.

Rename `application-example.yaml` to `application-dev.yaml` or another profile name and set the necessary variables within this YAML file, such as MongoDB connection string, Redis host and port, Cloudinary credentials, and SMTP details.
This approach avoids `.env` files and ensures Spring Boot profiles are utilized correctly.

### Install Dependencies

```bash
mvn clean install
```

OR

```
./mvnw clean install
```

### Run the Application

```bash
mvn spring-boot:run -Dspring-profiles-active=example
# OR
./mvnw spring-boot:run -Dspring-profiles-active=example
```

### Verify Setup

- API Documentation is available at `http://localhost:8080/swagger-ui.html`

---

## Code Formatting Setup

We use **GoogleJavaFormat** for code formatting.

### IntelliJ IDEA

1. Install the `Google Java Format` plugin from the Marketplace.
2. Set it as the default formatter under `Preferences > Code Style > Java`.

### VS Code

1. Install the `Google Java Format` extension.
2. Add to `settings.json`:

```json
"editor.defaultFormatter": "google.java-format"
```

---

## Contribution Guidelines

### Workflow

1. **Fork and clone** the repository.
2. **Create a new branch** for your feature:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make changes and commit**:
   ```bash
   git commit -m "Add feature XYZ"
   ```
4. **Push changes** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Create a Pull Request**:
   - Go to the original repository.
   - Click `New Pull Request` and select your branch.
6. **Code Review**:
   - PRs reviewed within 48 hours.
   - Follow formatting and include unit tests.
7. **Handling Issues**:
   - Use the `Issues` tab for bug reports and feature requests.

---

Thank you for contributing to Blogger Hub! 🚀

