# Guidelines

## General
- Before starting code edits, confirm the approach with the user. Present the plan first, then wait for approval before making changes.
- When answering questions about framework or library APIs, check the version used in the project and use MCP tools (if exists) for more accurate results.
- When the user says to stop investigating something or changes direction, immediately comply. Do not continue explaining or exploring the previous topic.

## Coding
- When writing code, prioritize readability over cleverness. 
- Add logging and error handling at system boundaries (API endpoints, external service calls). Don't add defensive handling inside internal logic.

## Testing
- Write Unit tests for business logic.
- Write Integration tests for endpoints.
- Write meaningful tests that verify behaviour.
- (For Java & Kotlin based projects) Prefer using testcontainers instead of mocking database.
- (For Java & Kotlin based projects) Prefer `wiremock` over `mockito` when mocking external services.
- Detect the build tool for the project and run the tests.
