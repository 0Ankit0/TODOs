# Development Workflow

## Branching Strategy

- Use `main` for production-ready code
- Use `dev` for ongoing development
- Feature branches: `feature/<name>`
- Bugfix branches: `bugfix/<name>`

## Code Style

- Follow C# and Blazor best practices
- Use Tailwind CSS utility classes for styling
- Use MudBlazor components for UI
- Write XML and inline documentation

## Commit Messages

- Use clear, descriptive messages
- Reference issues or features

## Pull Requests

- Require code review before merging
- Ensure all checks pass (build, tests, lint)

## Testing

- Unit tests for business logic
- UI tests for critical flows
- Manual testing on all platforms

## CI/CD

- Use GitHub Actions or Azure DevOps for automated builds and tests
- Deploy to app stores and web as needed
