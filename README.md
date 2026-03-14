# ModeMen

ModeMen is a .NET project featuring a structured architecture with Domain, Infrastructure, and Web layers.

## Structure

- `src/ModeMen.Domain`: Contains domain models and logic.
- `src/ModeMen.Infrastructure`: Contains data access and infrastructure services.
- `src/ModeMen.Web`: The web application entry point.
- `tests`: Contains test projects.

## Getting Started

1. Ensure you have the [.NET SDK](https://dotnet.microsoft.com/download) installed.
2. Clone this repository.
3. Run `dotnet build` from the root directory to build the solution.
4. Run `dotnet run --project src/ModeMen.Web` to start the web application.

## Tests

To run the tests, execute the following command:
```bash
dotnet test
```
