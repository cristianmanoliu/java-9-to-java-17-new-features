# java-9-to-java-17-new-features

Java 17 Maven project with small examples and tests covering language features introduced between Java 9 and Java 17.

Reference: [Java Release Notes on Reflectoring](https://reflectoring.io/java-release-notes/)

## Features Covered

Classes in `src/main/java/cma`:

- `PrivateInterfaceMethods` — private helper methods inside interfaces
- `LocalVariableTypeInference` — `var` for local variables
- `LocalVariableTypeInLambdaExpressions` — `var` in lambda parameters
- `SwitchExpressions` — arrow-syntax `switch` expressions
- `YieldKeyword` — returning values from `switch` blocks with `yield`
- `TextBlocks` — multiline string literals (`"""`)
- `PatternMatchingInstanceOf` — pattern matching for `instanceof`
- `Records` — `record` declarations and value equality
- `SealedClasses` — `sealed` class hierarchies with `permits`

Unit tests in `src/test/java/cma` use JUnit 5, AssertJ, and Log4j 2 (`src/main/resources/log4j2.xml`).

## Build and Test

Requires JDK 17+ and Maven.

```sh
mvn test
mvn compile
```
