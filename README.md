# migApp.Contracts

Shared Protocol Buffers and gRPC API contracts for the **MigApp** ecosystem, built with .NET 10.

This repository provides a single source of truth for service-to-service communication contracts, allowing backend services to share consistent API definitions without maintaining duplicate `.proto` files.

## Navigation

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Available Contracts](#available-contracts)
- [Getting Started](#getting-started)
- [Adding a New Contract](#adding-a-new-contract)
- [API Versioning and Compatibility](#api-versioning-and-compatibility)
- [Consuming Contracts](#consuming-contracts)
- [CI/CD](#cicd)
- [Project Resources](#project-resources)
- [License](#license)

## Features

- Centralized Protocol Buffers and gRPC API definitions.
- Shared contracts across MigApp backend services.
- Automatic C# client and server code generation.
- Versioned API contracts.
- Backward-compatible contract evolution guidelines.
- Automated build validation through GitHub Actions.

## Tech Stack

| Area | Technology |
|---|---|
| Platform | .NET 10 |
| API Definition | Protocol Buffers (proto3) |
| RPC Framework | gRPC |
| Serialization | Google.Protobuf |
| Code Generation | Grpc.Tools |
| gRPC Runtime API | Grpc.Core.Api |
| CI/CD | GitHub Actions |
| Source Control | Git, GitHub |

## Architecture

`migApp.Contracts` acts as a shared contract library between services in the MigApp ecosystem.

It contains API definitions rather than service implementations or business logic.

```mermaid
flowchart TD
    Contracts[migApp.Contracts]
    Cart[CartService]
    BFF[MigApp.Bff]
    
    Contracts --> Cart
    Contracts --> BFF
```

Both the gRPC server and its consumers use the same contract definitions.

This eliminates duplicated `.proto` files and reduces the risk of API contract inconsistencies.

## Project Structure

```text
migApp.Contracts/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   │   └── ci.yml
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
│
├── migApp.Contracts/
│   ├── Cart/
│   │   └── V1/
│   │       └── CartService.proto
│   │
│   └── migApp.Contracts.csproj
│
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

Contracts are organized by service and API version.

## Available Contracts

### Cart API

| Contract | Version | Description |
|---|---|---|
| `CartService.proto` | v1 | Shopping cart gRPC API |

The Cart API defines the following RPC methods:

| Method | Description |
|---|---|
| `AddCartItem` | Adds a product variant to the cart. |
| `ChangeCartItemQuantity` | Changes the quantity of a cart item. |
| `ClearCart` | Removes all items from the cart. |
| `RemoveCartItem` | Removes a specific cart item. |
| `RemoveUnavailableCartItems` | Removes unavailable items from the cart. |
| `GetCart` | Retrieves the current cart. |

## Getting Started

### Prerequisites

- .NET 10 SDK
- Git

### Clone the Repository

```bash
git clone https://github.com/Fode-afk/migApp.Contracts.git
cd migApp.Contracts
```

### Restore Dependencies

```bash
dotnet restore migApp.Contracts/migApp.Contracts.csproj
```

### Build the Project

```bash
dotnet build migApp.Contracts/migApp.Contracts.csproj --configuration Release
```

During the build, `Grpc.Tools` generates C# code from the `.proto` definitions.

Generated files are placed in the project's `obj` directory and should not be committed to source control.

## Adding a New Contract

New contracts should follow the existing service and version directory structure.

For example, adding a Catalog API:

```text
migApp.Contracts/
└── migApp.Contracts/
    ├── Cart/
    │   └── V1/
    │       └── CartService.proto
    │
    ├── Catalog/
    │   └── V1/
    │       └── CatalogService.proto
    │
    └── migApp.Contracts.csproj
```

Register the new `.proto` file in `migApp.Contracts.csproj`:

```xml
<ItemGroup>
  <Protobuf Include="Cart/V1/CartService.proto"
            GrpcServices="Both" />

  <Protobuf Include="Catalog/V1/CatalogService.proto"
            GrpcServices="Both" />
</ItemGroup>
```

Build the project to validate the contract and generate its C# types.

## API Versioning and Compatibility

API contracts follow semantic versioning at the API level through versioned packages and directories.

Example:

```protobuf
syntax = "proto3";

package cart.v1;

option csharp_namespace = "MigApp.Contracts.Cart.V1";
```

### Compatibility Rules

- Never change the field number of an existing protobuf field.
- Never reuse field numbers or names of deleted fields.
- Use `reserved` for removed field numbers and names.
- Prefer adding new fields instead of modifying existing ones.
- Avoid removing or renaming existing RPC methods.
- Introduce a new API version for breaking changes.
- Validate contract changes by building the project.

Example of reserving removed fields:

```protobuf
message CartResponse {
    string cart_id = 1;
    string buyer_id = 2;

    reserved 3;
    reserved "old_market";

    string market = 4;
}
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed contribution and compatibility guidelines.

## Consuming Contracts

Backend services can consume the shared contracts through a project reference.

For example:

```xml
<ItemGroup>
  <ProjectReference Include="..\..\migApp.Contracts\migApp.Contracts\migApp.Contracts.csproj" />
</ItemGroup>
```

The exact relative path depends on the consuming repository's directory structure.

### gRPC Server

The server can inherit from the generated service base class:

```csharp
public sealed class CartGrpcService : CartServiceBase
{
    // Implement RPC methods.
}
```

### gRPC Client

Consumers can use the generated client:

```csharp
var client = new CartServiceClient(channel);
```

Both the server and client use the same generated message types and service definitions.

## CI/CD

GitHub Actions automatically validates the project on:

- Pushes to `main`.
- Pull requests targeting `main`.
- Manual workflow dispatch.

The CI workflow performs:

1. Repository checkout.
2. .NET 10 SDK setup.
3. NuGet dependency restoration.
4. Release configuration build.

A successful build verifies that the protobuf definitions can be compiled into C# code.

## Project Resources

| Resource | Description |
|---|---|
| [Contributing](CONTRIBUTING.md) | Contribution and API compatibility guidelines. |
| [Security Policy](SECURITY.md) | Vulnerability reporting instructions. |
| [Issue Templates](.github/ISSUE_TEMPLATE/) | Bug reports and contract requests. |
| [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md) | Pull request guidelines. |
| [Code Owners](.github/CODEOWNERS) | Repository ownership configuration. |
| [GitHub Actions](.github/workflows/) | CI workflows. |
| [MIT License](LICENSE) | Project license. |

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
