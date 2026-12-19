# Contributing to migApp.Contracts

Thank you for your interest in contributing to migApp.Contracts!

This repository contains shared Protocol Buffers and gRPC API contracts used across the MigApp ecosystem.

## Development Setup

### Prerequisites

- .NET 10 SDK
- Git

### Clone the Repository

```bash
git clone https://github.com/Fode-afk/migApp.Contracts.git
cd migApp.Contracts
```

### Build the Project

```bash
dotnet restore migApp.Contracts/migApp.Contracts.csproj
dotnet build migApp.Contracts/migApp.Contracts.csproj --configuration Release
```

## Contract Organization

Contracts are organized by service and API version:

```text
migApp.Contracts/
└── migApp.Contracts/
    ├── Cart/
    │   └── V1/
    │       └── CartService.proto
    └── migApp.Contracts.csproj
```

New contracts should follow the same structure.

## Protocol Buffer Compatibility Rules

Existing contracts must remain backward compatible whenever possible.

When modifying `.proto` files:

- Never change the field number of an existing field.
- Never reuse field numbers or names of deleted fields.
- Use `reserved` to prevent reuse of removed field numbers and names.
- Do not change the type of an existing field in a way that breaks wire compatibility.
- Prefer adding new fields instead of modifying existing ones.
- Avoid removing or renaming existing RPC methods.
- Introduce a new API version (for example, `V2`) for breaking changes.

Example:

```protobuf
message CartResponse {
    string cart_id = 1;
    string buyer_id = 2;

    reserved 3;
    reserved "old_market";

    string market = 4;
}
```

## API Versioning

API versions are represented in the package and directory structure:

```protobuf
package cart.v1;
```

```text
Cart/
├── V1/
│   └── CartService.proto
└── V2/
    └── CartService.proto
```

Breaking changes should be introduced in a new version instead of silently changing an existing contract.

## Pull Requests

All changes must be submitted through a pull request targeting `main`.

Before submitting a pull request:

- Ensure the project builds successfully.
- Verify that generated gRPC code compiles.
- Check that existing field numbers and names remain compatible.
- Describe the contract changes and their impact on consuming services.
- Identify which services may need to be updated.

GitHub Actions CI checks must pass before merging.

## Commit Messages

Use Conventional Commits:

- `feat:` — new API contracts or capabilities.
- `fix:` — corrections to existing contracts.
- `docs:` — documentation changes.
- `refactor:` — contract organization or non-breaking restructuring.
- `ci:` — CI/CD changes.
- `chore:` — maintenance tasks.

Example:

```text
feat: add catalog v1 contracts
fix: correct cart response field definition
docs: document protobuf compatibility rules
```

## Questions and Issues

For bugs, suggestions, or questions, please use the GitHub Issues section.

Thank you for helping maintain consistent and reliable API contracts across MigApp!
