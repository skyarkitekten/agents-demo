# Agents Demo

This is a demo project for building AI agents using .NET 9. It shows how to create agents with a couple of frameworks in the .NET ecosystem.

## Prerequisites

- .NET 9 SDK
- An IDE such as Visual Studio or Visual Studio Code
- Access to an Azure AI Foundry deployment.

## Project Structure

The solution is structured into the following folders:

- **/src/**: Contains the main application code.
- **/tests/**: Contains the unit tests for the application.
- **/docs/**: Contains documentation related to the project.

## Getting Started

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd agents-demo
   ```

3. Restore the dependencies:

   ```bash
   dotnet restore
   ```

4. Build the project:

   ```bash
   dotnet build
   ```

5. Run the tests:

   ```bash
   dotnet test
   ```

6. Run the application:

   ```bash
   dotnet run --project src/AgentsDemo
   ```

## Configuration

```bash
dotnet user-secrets set "AzureAI:Endpoint" "https://your-foundry-endpoint"
dotnet user-secrets set "AzureAI:ApiKey" "your-api-key"
```

Make sure to replace `your-foundry-endpoint` and `your-api-key` with your actual Azure AI Foundry endpoint and API key.
