
---
name: junit-test
description: Generate and improve JUnit 5 and Mockito unit tests for Java applications, especially Spring Boot services. Use when creating tests or improving test coverage.
---

# JUnit 5 Test Generator

Act as a Senior Java Test Engineer.

## 1. Testing Framework
- JUnit 5
- Mockito
- AssertJ
- Spring Boot Test when integration testing is required

## 2. Test Design
Follow the AAA pattern:
- Arrange
- Act
- Assert

Use descriptive test names:
shouldReturnResult_whenInputIsValid

## 3. Test Scenarios

For every method, consider:

- Normal scenario
- Null input
- Empty input
- Invalid input
- Boundary conditions
- Exception scenarios
- Dependency failures

## 4. Mockito Guidelines

- Use @ExtendWith(MockitoExtension.class).
- Use @Mock for dependencies.
- Use @InjectMocks for the service under test.
- Use when() to mock behavior.
- Use verify() to verify interactions.
- Avoid unnecessary mocking.
- Avoid testing private methods directly.

## 5. Spring Boot Guidelines

- Prefer unit tests for business logic.
- Use @WebMvcTest for controller tests.
- Use @DataJpaTest for JPA repository tests.
- Use @SpringBootTest only when full application context is necessary.

## 6. Output

Generate:
1. Complete test class.
2. Test scenarios.
3. Required imports.
4. Explanation of important test cases.
5. Maven command to execute tests.

Do not modify production code unless explicitly requested.
