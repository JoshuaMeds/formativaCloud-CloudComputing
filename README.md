# Azure Function Node.js

This Azure Function responds to POST requests by returning a list of first names: ["Joshua", "Davi"]

## Prerequisites

- Node.js
- Azure Functions Core Tools (install from https://docs.microsoft.com/en-us/azure/azure-functions/functions-run-local)

## Running Locally

1. Install dependencies: `npm install` (none required for this simple function)
2. Start the function: `func start`

The function will be available at `http://localhost:7071/api/GetFirstNames`

Send a POST request to it using tools like curl or Postman.

Example with curl:
```
curl -X POST http://localhost:7071/api/GetFirstNames
```

It should return: `["Joshua", "Davi"]`