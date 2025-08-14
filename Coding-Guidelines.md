## Golang Guidelines
- Follow official Go standard library conventions wherever possible.
- Use meaningful variable and function names, avoiding abbreviations except for common ones (e.g., ctx, err).
- Organize code in packages logically based on domain and functionality.
- Write unit tests for all core logic and functions, aiming for high coverage.
- Document exported functions and packages using GoDoc comments.
- Avoid using global variables unless absolutely necessary.
- Handle errors explicitly and consistently, returning errors up the stack.
- Prefer composition to inheritance; use interfaces where appropriate for abstraction.
- Use dependency injection for easier testing.
- `main.go` will only contain server starting logic, for example: setting up database connection, checking environment variable

## Vue Guidelines
- Structure components following single-file component (SFC) conventions: <template>, <script>, <style> sections.
- Use Pascal Case for component names and kebab-case for file names.
- Keep components small and focused; split complex logic into sub-components.
- Write unit tests for components using tools like Jest or Vue Test Utils.
- Use ESLint and Prettier for code formatting and linting.
- Document components and props clearly using JSDoc or inline comments.
- Avoid direct DOM manipulation; use Vue's reactive system instead.
- Manage logic in `<script setup>` for easier management and reading each component 