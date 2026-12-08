# JUnit

A [Java] project demonstrating unit testing with JUnit [5/4], covering [what you're testing, e.g. a calculator, string utilities, a service layer].

## Tech Stack

- Java [17]
- JUnit [5.10]
- [Maven / Gradle]
- [Mockito, if used]

## Project Structure

```
JUnit/
├── src/
│   ├── main/java/        # Application code
│   └── test/java/        # JUnit test classes
├── pom.xml               # [or build.gradle]
└── README.md
```

## Prerequisites

- JDK [17] or higher
- Maven [3.9+] (or Gradle)

## Getting Started

```bash
git clone https://github.com/manthan2325/JUnit.git
cd JUnit
```

## Running the Tests

```bash
# Maven
mvn test

# Gradle
./gradlew test
```

To run a single test class:

```bash
mvn -Dtest=[YourTestClass] test
```

## What's Covered

- [Feature or class 1]: [what the tests verify]
- [Feature or class 2]: [what the tests verify]
- Annotations used: `@Test`, `@BeforeEach`, `@AfterEach`, `@ParameterizedTest`, `@DisplayName`
- Assertions: `assertEquals`, `assertTrue`, `assertThrows`, etc.

## Example

```java
@Test
@DisplayName("Adds two numbers")
void testAdd() {
    assertEquals(5, calculator.add(2, 3));
}
```

## Author

**Manthan Shrikanth Hanchate**
GitHub: [@manthan2325](https://github.com/manthan2325)