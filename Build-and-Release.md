# Build and Release (Internal)

This document covers the LSCore build project, version upgrade tooling, and the release process.

---

## LSCore.Build Project

**Location:** `src/LSCore.Build/LSCore.Build.csproj`

The `LSCore.Build` project is a non-publishable aggregation project. It references every packable project in the LSCore solution, serving two purposes:

1. **Build verification** -- building `LSCore.Build` compiles the entire LSCore ecosystem in one step, catching cross-project compilation errors early.
2. **NuGet pack orchestration** -- the project is configured with `<Configuration>Release</Configuration>` hardcoded in its property group, making it the entry point for producing release-mode builds of all packages.

The project itself contains no source code (no `.cs` files). It is purely a `.csproj` with project references.

### Referenced Projects

The build project references the full set of LSCore packages:

| Area | Projects |
|---|---|
| API Client | `LSCore.ApiClient.Rest`, `LSCore.ApiClient.Rest.DependencyInjection` |
| Authentication | `LSCore.Auth.Key.DependencyInjection`, `LSCore.Auth.Permission.Contracts`, `LSCore.Auth.Permission.DependencyInjection`, `LSCore.Auth.Permission.Domain`, `LSCore.Auth.Role.Contracts`, `LSCore.Auth.Role.DependencyInjection`, `LSCore.Auth.Role.Domain`, `LSCore.Auth.UserPass.Contracts`, `LSCore.Auth.UserPass.DependencyInjection`, `LSCore.Auth.UserPass.Domain` |
| Dependency Injection | `LSCore.DependencyInjection` |
| Exceptions | `LSCore.Exceptions`, `LSCore.Exceptions.DependencyInjection` |
| Logging | `LSCore.Logging` |
| Mapper | `LSCore.Mapper.Contracts`, `LSCore.Mapper.Domain` |
| Repository | `LSCore.Repository.Contracts`, `LSCore.Repository` |
| Sort and Page | `LSCore.SortAndPage.Contracts`, `LSCore.SortAndPage.Domain` |
| Validation | `LSCore.Validation.Contracts`, `LSCore.Validation.Domain` |

When a new LSCore package is created, a corresponding `<ProjectReference>` must be added to `LSCore.Build.csproj`.

---

## Version Upgrade Tooling

**Location:** `tools/version-upgrade/`

A Node.js tool that bumps the `<Version>` element in every `.csproj` file under `src/` and commits the change. All LSCore packages share a single version number.

### Files

| File | Purpose |
|---|---|
| `version-upgrade.js` | Main script. Parses `.csproj` XML, updates `<Version>`, writes files back, then runs the shell script. |
| `version-upgrade.sh` | Post-update shell script. Stages all changes and creates a git commit with the message `"Version upgrade to {version}"`. |
| `version-upgrade.config` | JSON file tracking the current version. Example: `{"currentVersion":"9.1.4"}` |
| `package.json` | Node.js dependencies. Requires `fast-xml-parser` (^4.4.0). |

### How It Works

1. Reads `version-upgrade.config` to determine the current version.
2. Computes the next version:
   - **Patch bump** (default): increments the third segment (`9.1.4` becomes `9.1.5`).
   - **Minor bump** (`--upgrade-minor` flag): increments the second segment and resets patch to zero (`9.1.4` becomes `9.2.0`).
3. Recursively finds every `.csproj` file under `src/` in directories starting with `LSCore`.
4. Parses each `.csproj` as XML, sets `Project.PropertyGroup.Version` to the new version, and writes it back.
5. Updates `version-upgrade.config` with the new version.
6. Runs `version-upgrade.sh`, which:
   - Stages all changes under the repository root (`git add ../../.`).
   - Commits with the message `"Version upgrade to {version}"`.

### Running the Tool

```bash
cd tools/version-upgrade

# Install dependencies (first time only)
npm install

# Patch bump (e.g., 9.1.4 -> 9.1.5)
node version-upgrade.js

# Minor bump (e.g., 9.1.4 -> 9.2.0)
node version-upgrade.js --upgrade-minor
```

### Version Format

LSCore uses a three-segment version (`major.minor.patch`) for standard releases tracked in `version-upgrade.config`. Hotfix releases add a fourth segment (e.g., `9.1.4.1`) which is applied manually outside this tool.

---

## NuGet Packaging

Each LSCore project is an independent NuGet package. The `.csproj` files include standard NuGet packaging metadata:

```xml
<PropertyGroup>
    <Version>9.1.4.1</Version>
    <RepositoryUrl>https://github.com/LimitlessSoft/LSCore</RepositoryUrl>
    <PackageLicenseFile>LICENSE</PackageLicenseFile>
    <PackageRequireLicenseAcceptance>True</PackageRequireLicenseAcceptance>
    <PackageReadmeFile>README.md</PackageReadmeFile>
    <Description>Package description here</Description>
</PropertyGroup>
```

Both the `LICENSE` file and `README.md` are included in each package via `<None>` and `<Content>` items with `Pack=True`.

To produce NuGet packages:

```bash
# Pack a single project
dotnet pack src/LSCore.DependencyInjection/LSCore.DependencyInjection.csproj -c Release

# Pack all projects via the build aggregation project
dotnet build src/LSCore.Build/LSCore.Build.csproj
```

---

## Release Process

A typical release follows these steps:

### Standard Release (patch or minor)

1. **Bump versions** -- run the version-upgrade tool from `tools/version-upgrade/`:
   ```bash
   cd tools/version-upgrade
   node version-upgrade.js           # patch bump
   # or
   node version-upgrade.js --upgrade-minor  # minor bump
   ```
   This updates all `.csproj` files and creates a commit automatically.

2. **Push and open a PR** -- push the version-upgrade branch and open a pull request against `main`.

3. **Merge** -- once the PR is approved and merged, the new version is live on `main`.

4. **Pack and publish** -- produce and push NuGet packages from the merged `main` branch.

### Hotfix Release

Hotfix versions use a fourth version segment (e.g., `9.1.4.1`). These are applied manually:

1. Create a branch (e.g., `hotfix/9.1.4.1`).
2. Apply the fix.
3. Manually update the `<Version>` in affected `.csproj` files to the hotfix version.
4. Open a PR, merge, pack, and publish.

The `version-upgrade.config` file is **not** updated for hotfix releases -- it continues tracking the three-segment base version.
