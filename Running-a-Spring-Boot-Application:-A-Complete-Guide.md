# Running a Spring Boot Application: A Complete Guide

## Overview
This guide provides step-by-step instructions on handling dependencies and running a Spring Boot application across different development environments, including VS Code, IntelliJ IDEA, and the command line using Maven.

---

## 1. Using VS Code

VS Code requires extensions for Java and Maven to effectively manage and run Spring Boot projects.

### **Setup & Dependency Management**
1. **Install the Maven for Java Extension**
   - Search for "Maven for Java" in the VS Code marketplace and install it.

2. **Open the Project**
   - Open the cloned Spring Boot project in VS Code.

3. **Resolve Dependencies**
   - The extension should detect the `pom.xml` and start resolving dependencies automatically.
   - If needed, manually update:
     ```sh
     Right-click on pom.xml -> Maven: Update Project
     ```

4. **Build the Project (Recommended)**
   - Right-click on `pom.xml` -> "Maven: Run Lifecycle Goals..."
   - Enter `clean install` and press Enter.

### **Running the Application**
#### **Using the Spring Boot Extension**
1. Install "Spring Boot Extension Pack" from the VS Code marketplace.
2. Locate the `Application` class.
3. Click **Run** above the class to start the application.
4. To run with a specific profile (e.g., `dev`), create a `launch.json` configuration.

#### **Alternative Method (Without Extensions)**
1. Open the terminal in VS Code (`View -> Terminal`).
2. Navigate to the project root.
3. Run:
   ```sh
   mvn spring-boot:run -Dspring.profiles.active=dev
   ```

---

## 2. Using IntelliJ IDEA

IntelliJ IDEA offers built-in Maven integration, making dependency management easier.

### **Setup & Dependency Management**
1. **Import the Project**
   - Open IntelliJ IDEA and select "Import Project" -> Choose the root directory.

2. **Resolve Dependencies**
   - Right-click on the project -> "Maven" -> "Reimport."

3. **Build the Project (Recommended)**
   - Click **Build** -> "Rebuild Project."

### **Running the Application**
#### **Using IntelliJ Run Configurations**
1. Locate the main `Application` class (`@SpringBootApplication`).
2. Right-click and select **Run 'YourApplicationClassName'**.
3. To use a profile, edit the run configuration:
   - Go to **Run -> Edit Configurations**.
   - Add a program argument: `--spring.profiles.active=dev`.

#### **Alternative Method (Terminal)**
1. Open the IntelliJ terminal (`View -> Tool Windows -> Terminal`).
2. Navigate to the project root.
3. Run:
   ```sh
   mvn spring-boot:run -Dspring.profiles.active=dev
   ```

---

## 3. Using Maven Directly (Command Line)

For a minimal setup without an IDE, use Maven directly.

### **Setup & Dependency Management**
1. **Navigate to the project directory**
   ```sh
   cd /path/to/project
   ```

2. **Install Dependencies & Build the Project**
   ```sh
   mvn clean install
   ```
   - `clean`: Removes the `target` directory.
   - `install`: Downloads dependencies and compiles the project.

### **Running the Application**
```sh
mvn spring-boot:run -Dspring.profiles.active=dev
```

---

## Key Considerations

- **Maven Local Repository:** Dependencies are stored in `~/.m2/repository`.
- **Proxy Issues:** If behind a corporate proxy, configure `settings.xml` in `~/.m2/`.
- **Profiles:** Use `-Dspring.profiles.active=dev` to specify profiles.
- **Troubleshooting:** Run `mvn clean install` if you encounter dependency issues.
- **IDE-Specific Configurations:** Each IDE has advanced debugging and run options.

By following this guide, you can efficiently manage and run your Spring Boot application in different environments. Choose the method that best fits your workflow!

