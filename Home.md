# LSCore Internal Documentation

Internal documentation for LSCore contributors and maintainers.

For public documentation, see the [public wiki](https://github.com/LimitlessSoft/LSCore-docs/wiki).

---

## Contents

- [Architecture Overview](Internal-Architecture) -- High-level architecture, module dependency graph, design principles
- [Project Structure](Internal-Project-Structure) -- Directory layout, all projects, naming conventions
- [Contributing](Internal-Contributing) -- Dev setup, branching, code style, PR process
- [Build and Release](Internal-Build-and-Release) -- Build project, version tooling, release process
- [Dependency Injection](Internal-Dependency-Injection) -- Convention-based assembly scanning internals

### Module Internals

- [Auth](Internal-Auth) -- Middleware pipelines, JWT internals, adding new auth types
- [Repository](Internal-Repository) -- Base repository internals, entity map discovery
- [Validation](Internal-Validation) -- Validation pipeline, scanning, integration points
- [Exceptions](Internal-Exceptions) -- Middleware switch logic, response format
- [API Client](Internal-API-Client) -- Request building, HttpClient lifecycle
- [Mapper](Internal-Mapper) -- Runtime resolution, assembly scanning
- [Sort and Page](Internal-Sort-and-Page) -- Dynamic sorting, pagination calculation
