# LSCore Internal Documentation

Internal documentation for LSCore contributors and maintainers.

For public documentation, see the [public wiki](https://github.com/LimitlessSoft/LSCore-docs/wiki).

---

## Contents

- [Architecture Overview](Architecture) -- High-level architecture, module dependency graph, design principles
- [Project Structure](Project-Structure) -- Directory layout, all projects, naming conventions
- [Contributing](Contributing) -- Dev setup, branching, code style, PR process
- [Build and Release](Build-and-Release) -- Build project, version tooling, release process
- [Dependency Injection](Dependency-Injection) -- Convention-based assembly scanning internals

### Module Internals

- [Auth](Auth) -- Middleware pipelines, JWT internals, adding new auth types
- [Repository](Repository) -- Base repository internals, entity map discovery
- [Validation](Validation) -- Validation pipeline, scanning, integration points
- [Exceptions](Exceptions) -- Middleware switch logic, response format
- [API Client](API-Client) -- Request building, HttpClient lifecycle
- [Mapper](Mapper) -- Runtime resolution, assembly scanning
- [Sort and Page](Sort-and-Page) -- Dynamic sorting, pagination calculation
