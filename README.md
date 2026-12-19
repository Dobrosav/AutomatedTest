# AutomatedTest

Automated web testing project using **Selenium WebDriver** with **JUnit 5** for browser automation and testing.

## Features

- **Selenium WebDriver** integration for cross-browser testing
- **JUnit 5** for test framework
- **WebDriverManager** for automatic driver management
- **Maven** build system
- Example test cases for internship/practice scenarios

## Tech Stack

- **Language**: Java 8+
- **Testing**: Selenium WebDriver, JUnit 5
- **Driver Management**: WebDriverManager (Bonigarcia)
- **Build Tool**: Apache Maven

## Project Structure

```
AutomatedTest/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── internship/
│   │           └── Main.java          # Main entry point
│   └── test/
│       └── java/
│           └── internship/
│               └── test/
│                   └── RunTest.java   # Test cases
├── pom.xml                            # Maven configuration
└── README.md
```

## Prerequisites

- **Java JDK 8** or higher
- **Apache Maven** 3.6+
- Compatible browser (Chrome, Firefox, etc.) installed

## Building

```bash
mvn clean compile
```

## Running Tests

```bash
mvn test
```

This will:
1. Download required dependencies (Selenium, WebDriverManager, JUnit)
2. Automatically download the appropriate browser driver
3. Execute all test cases in `src/test/java`

## Configuration

The project uses `pom.xml` for dependency management. Key dependencies:

- `org.seleniumhq.selenium:selenium-java:3.141.59`
- `io.github.bonigarcia:webdrivermanager:4.3.1`
- `org.junit.jupiter:junit-jupiter-api:5.4.2`
- `org.junit.jupiter:junit-jupiter-engine:5.4.2`

## License

Educational / Practice project.
