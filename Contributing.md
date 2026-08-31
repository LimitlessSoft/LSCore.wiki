# Contributing to LSCore

This guide covers everything needed to set up a development environment, understand the branching and release workflow, follow code style standards, and contribute new features or modules.

---

## Development Environment Setup

### Prerequisites

- **.NET 10.0 SDK** -- all projects target `net10.0`
- **Node.js** -- required for the version-upgrade tool (`tools/version-upgrade/`)
- **Visual Studio 2022 (17.6+)** or **JetBrains Rider** or **VS Code with C# Dev Kit**
- **Git**

### Getting Started

1. Fork the repository at `https://github.com/LimitlessSoft/LSCore`.

2. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/LSCore.git
   cd LSCore
   ```

3. Restore dependencies and build:
   ```bash
   dotnet restore
   dotnet build
   ```

4. Install version-upgrade tool dependencies (only needed for version bumps):
   ```bash
   cd tools/version-upgrade
   npm install
   cd ../..
   ```

5. Open `LSCore.sln` in your IDE.

### Running Sample Applications

Sample apps live under `src/SampleApps/`. Each is an ASP.NET Core Web API:

```bash
dotnet run --project src/SampleApps/Validation/Sample.Validation.Api
```

---

## Branching Strategy

LSCore uses a structured branching model based on advance branches:

1. **`main`** -- The stable release branch. Every push to `main` triggers the NuGet publish pipeline. Never commit directly to `main`.

2. **`advance/X.X.X`** -- The active development branch for the next version (e.g., `advance/9.1.5`). All feature and bugfix branches are created from and merged back into this branch.

3. **`hotfix/X.X.X.X`** -- Hotfix branches for critical patches to the current release (e.g., `hotfix/9.1.4.1`). Created from `main`, merged back into `main`.

### Contributing Workflow

1. Check [Discussions > Releases/Next Release](https://github.com/LimitlessSoft/LSCore/discussions) to see what is being worked on.

2. If you want to implement a new feature, propose it in [Request Feature](https://github.com/LimitlessSoft/LSCore/discussions/categories/request-feature) first to confirm it will be accepted.

3. If you find a bug, report it at [Issues](https://github.com/LimitlessSoft/LSCore/issues).

4. Branch from the current `advance/X.X.X` branch:
   ```bash
   git checkout advance/9.1.5
   git checkout -b feature/my-new-feature
   ```

5. Make your changes, commit, and push.

6. Open a Pull Request targeting `advance/X.X.X` (not `main`).

---

## Code Style

### CSharpier Configuration

The project uses [CSharpier](https://csharpier.com/) as the code formatter. Configuration is in `.csharpierrc`:

```json
{
    "printWidth": 100,
    "useTabs": true,
    "tabWidth": 4,
    "endOfLine": "LF"
}
```

Key rules:
- **Indentation**: Tabs (width 4)
- **Line width**: 100 characters
- **Line endings**: LF (Unix-style)

### Running CSharpier

Format all files:
```bash
dotnet csharpier .
```

Check formatting without modifying files:
```bash
dotnet csharpier --check .
```

### General Style Conventions

- **Nullable reference types** enabled (`<Nullable>enable</Nullable>`) in all projects.
- **Implicit usings** enabled (`<ImplicitUsings>enable</ImplicitUsings>`).
- **File-scoped namespaces** used throughout (e.g., `namespace LSCore.Validation.Contracts;`).
- **Primary constructors** used where applicable (C# 12 feature).
- **One type per file**, named after the type.
- **Extension methods** placed in a class named `Extensions` within the module's namespace.
- The abbreviation `LS` is declared as acceptable in `LSCore.sln.DotSettings` for ReSharper/Rider.

---

## How to Add a New Module

Follow this step-by-step guide to add a new module to LSCore. This example adds a hypothetical `LSCore.Cache` module.

### 1. Create the Project Structure

Determine which layers your module needs:

- **Contracts only**: If the module is purely data types or interfaces.
- **Contracts + Domain**: If it has implementation logic but no ASP.NET middleware.
- **Contracts + Domain + DependencyInjection**: If it requires middleware or explicit DI registration.

Create directories under `src/`:

```
src/LSCore.Cache/
    LSCore.Cache.Contracts/
    LSCore.Cache.Domain/
    LSCore.Cache.DependencyInjection/   (if needed)
```

### 2. Create .csproj Files

Each project needs a `.csproj` with the standard metadata. Use an existing project as a template:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <RepositoryUrl>https://github.com/LimitlessSoft/LSCore</RepositoryUrl>
    <PackageLicenseFile>LICENSE</PackageLicenseFile>
    <PackageRequireLicenseAcceptance>True</PackageRequireLicenseAcceptance>
    <PackageReadmeFile>README.md</PackageReadmeFile>
    <Version>10.0.0</Version>
    <Description>Package containing contracts used by LSCore.Cache.</Description>
  </PropertyGroup>
  <ItemGroup>
    <None Include="..\..\LICENSE">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
      <Pack>True</Pack>
      <PackagePath>\</PackagePath>
    </None>
  </ItemGroup>
  <ItemGroup>
    <Content Include="..\..\README.md">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
      <Pack>True</Pack>
      <PackagePath>\</PackagePath>
    </Content>
  </ItemGroup>
</Project>
```

### 3. Set Up Dependencies

Follow the layering rules:

- **Contracts**: Reference only external packages or shared LSCore contracts (e.g., `LSCore.Exceptions`). Never reference Domain or DI projects.
- **Domain**: Reference the Contracts project. Optionally reference `LSCore.DependencyInjection` if using the static container.
- **DependencyInjection**: Reference both Contracts and Domain. Add `<FrameworkReference Include="Microsoft.AspNetCore.App" />` if using ASP.NET Core types.

### 4. Define Interfaces (Contracts)

```csharp
namespace LSCore.Cache.Contracts;

public interface ILSCoreCache<TKey, TValue>
{
    TValue? Get(TKey key);
    void Set(TKey key, TValue value);
}
```

### 5. Implement (Domain)

```csharp
using LSCore.Cache.Contracts;

namespace LSCore.Cache.Domain;

public class LSCoreCacheManager<TKey, TValue> : ILSCoreCache<TKey, TValue>
{
    // implementation
}
```

### 6. Wire Up DI (DependencyInjection, if needed)

```csharp
using Microsoft.AspNetCore.Builder;

namespace LSCore.Cache.DependencyInjection;

public static class Extensions
{
    public static void AddLSCoreCache(this WebApplicationBuilder builder)
    {
        // register services
    }

    public static void UseLSCoreCache(this WebApplication app)
    {
        // add middleware if needed
    }
}
```

### 7. Add to Solution

```bash
dotnet sln LSCore.sln add src/LSCore.Cache/LSCore.Cache.Contracts/LSCore.Cache.Contracts.csproj
dotnet sln LSCore.sln add src/LSCore.Cache/LSCore.Cache.Domain/LSCore.Cache.Domain.csproj
```

### 8. Add to Build Project

Add project references to `src/LSCore.Build/LSCore.Build.csproj`:

```xml
<ProjectReference Include="..\LSCore.Cache\LSCore.Cache.Contracts\LSCore.Cache.Contracts.csproj"/>
<ProjectReference Include="..\LSCore.Cache\LSCore.Cache.Domain\LSCore.Cache.Domain.csproj"/>
```

### 9. Add to CI/CD Pipeline

Add pack-and-publish jobs for each new package in `.github/workflows/pack-and-publish-nuget.yml`. Copy an existing job block and update paths.

### 10. Create a Sample App (optional but recommended)

Create a sample under `src/SampleApps/Cache/Sample.Cache.Api/` demonstrating usage.

---

## How to Add a Feature to an Existing Module

1. Identify which layer the change belongs to:
   - **New interface or data type** --> Contracts
   - **New implementation logic** --> Domain
   - **New middleware or DI registration** --> DependencyInjection

2. Follow existing naming conventions in that project.

3. If adding a new service class with an interface, follow the `I{ClassName}` convention so the DI scanner picks it up automatically.

4. If adding a new mapper, implement `ILSCoreMapper<TSource, TDestination>`. It will be auto-registered as a singleton.

5. If adding a new validator, extend `LSCoreValidatorBase<TRequest>`. It will be auto-registered as a singleton.

6. Update or create a sample app to demonstrate the new feature.

---

## Testing Approach

The project does not currently include a formal test suite. When contributing:

- Verify your changes compile by building the solution: `dotnet build`
- Test manually using the sample applications
- Ensure the build project (`LSCore.Build`) compiles successfully, as it references all packages

---

## PR Process

1. Ensure your branch is up to date with the target `advance/X.X.X` branch.

2. Run CSharpier to format code:
   ```bash
   dotnet csharpier .
   ```

3. Build the full solution:
   ```bash
   dotnet build
   ```

4. Push your branch and open a PR targeting `advance/X.X.X`.

5. Describe what your PR does and why in the PR description.

6. Wait for maintainer review.

---

## Version Upgrade Process

All LSCore packages share a synchronized version number. Maintainers use the version-upgrade tool to bump versions.

### How It Works

The tool is in `tools/version-upgrade/` and uses Node.js with `fast-xml-parser` to modify `.csproj` files.

### Running a Version Upgrade

From within the `tools/version-upgrade/` directory:

```bash
cd tools/version-upgrade

# Patch version bump (e.g., 10.0.0 -> 10.0.1)
node version-upgrade.js

# Minor version bump (e.g., 10.0.0 -> 10.1.0)
node version-upgrade.js --upgrade-minor

# Major version bump (e.g., 10.0.0 -> 11.0.0). The major tracks the targeted
# .NET version, so this also means retargeting every csproj -- read
# Build-and-Release "Major Releases" before running it.
node version-upgrade.js --upgrade-major
```

The tool will:

1. Read the current version from `version-upgrade.config`.
2. Increment the patch (or minor) version.
3. Update `<Version>` in every `.csproj` file under `src/LSCore.*`.
4. Run `version-upgrade.sh` which stages all changes and commits with the message `"Version upgrade to X.X.X"`.

### Important Notes

- Always run from within the `tools/version-upgrade/` directory.
- Only maintainers should run version upgrades.
- The tool scans only projects under `src/` whose directory name starts with `LSCore`.
- Sample app projects are not versioned by this tool.

---

## Updating the Documentation

LSCore documentation is split in two, and the halves are **not** the same kind of thing:

| Docs | Visibility | Content | Where it lives |
|---|---|---|---|
| **LSCore wiki** (private) | Repo members only | Architecture, internals, contributing, build/release | https://github.com/LimitlessSoft/LSCore/wiki |
| **Public docs site** | Everyone | Usage docs, getting started, API reference, samples | https://core.wiki.limitlesssoft.com |

The public half used to be a wiki and no longer is. `LSCore-docs/wiki` still exists but is a stub
that only redirects to the site -- editing it publishes nothing. The site is a Jekyll build served
by GitHub Pages from `docs/` in the `LSCore-docs` **repository**, on the custom domain in
`docs/CNAME` (`limitlesssoft.github.io/LSCore-docs` redirects there).

### How to Edit

```bash
# Private wiki -- a wiki Git repo, pages at the top level
git clone git@github.com:LimitlessSoft/LSCore.wiki.git
cd LSCore.wiki
# edit files...
git add -A && git commit -m "Update X docs" && git push

# Public docs -- an ordinary repo, pages under docs/ with Jekyll front matter
git clone git@github.com:LimitlessSoft/LSCore-docs.git
cd LSCore-docs/docs
# edit files...
git add -A && git commit -m "Update X docs" && git push
```

Public pages carry Jekyll front matter (`layout`, `title`, `nav_order`); keep it when editing, and
copy it from a sibling page when adding one, or the page will not appear in the site navigation.
Pushing to the default branch republishes the site.

### Keeping the Two in Sync

Every time you update the private wiki, consider whether the change also affects the public site. Common cases:

- **New module added** -- add internal docs to the wiki AND public usage docs to the site
- **API change** (renamed method, changed signature, new parameter) -- update both the internal implementation docs and the public usage docs
- **Architecture or convention change** -- update the wiki; if it changes how consumers use the library, update the site too
- **Bug fix or internal refactor with no API change** -- wiki only
- **Release** -- the public pages state the target framework and current version in prose; this is
  swept automatically by `sync-public-docs.sh` at [step 5 of the release](Build-and-Release#5-refresh-the-public-docs),
  so it is not a manual step. Prose that must keep naming an older release needs a
  `<!-- version-sweep:ignore -->` marker around it

When in doubt, update both. The public site should always reflect what consumers need to know.

---

## Communication

- **GitHub Discussions**: For feature requests, questions, and release planning.
  - [Request Feature](https://github.com/LimitlessSoft/LSCore/discussions/categories/request-feature)
  - [Releases/Next Release](https://github.com/LimitlessSoft/LSCore/discussions)
- **GitHub Issues**: For bug reports -- [Issues](https://github.com/LimitlessSoft/LSCore/issues)
- **Discord**: Join at [https://discord.gg/PTWERkBV](https://discord.gg/PTWERkBV)
