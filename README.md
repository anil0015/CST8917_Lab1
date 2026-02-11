# CST8917_Lab1
# TextAnalyzer Azure Function
## Overview
This project is a serverless **Text Analyzer** built with **Azure Functions** (Python). It provides two endpoints:

1. `/api/TextAnalyzer` – Analyzes text and returns statistics (word count, character count, sentence count, etc.).
2. `/api/GetAnalysisHistory` – Retrieves previously analyzed results from the database.

---

## Prerequisites

Before starting, ensure you have:

- **Azure Account** – Active subscription  
- **Visual Studio Code** – Code editor  
- **Azure Functions Extension** – VS Code extension for Azure Functions  
- **Python 3.12** – Programming language runtime  
- **Python Extension** – VS Code extension for Python  

---

## Setup Instructions (Local Development)

1. **Create the Azure Functions Project**  
   - VS Code Command Palette (`F1`) → `Azure Functions: Create New Project...`  
   - Language: Python, Template: HTTP trigger, Function name: `HttpExample`  
   - Authorization level: anonymous  

2. **Configure local settings**  
   - Open `local.settings.json`  
   - Update `AzureWebJobsStorage`:
     ```json
     "AzureWebJobsStorage": "UseDevelopmentStorage=true"
     ```
   - Add your database connection string:
     ```json
     "DATABASE_CONNECTION_STRING": "your-connection-string-here"
     ```

3. **Start Azurite Storage Emulator**  
   - VS Code: `F1` → `Azurite: Start`  
   - Or CLI: `azurite --silent --location .azurite --debug .azurite/debug.log`

4. **Run the function locally**  
   - VS Code: Press `F5`  
   - CLI: `func start`  

5. **Test the function**  
   - Text Analyzer endpoint (GET request in browser):
     ```
     http://localhost:7071/api/TextAnalyzer?text=Serverless computing is amazing.
     ```
   - History endpoint:
     ```
     http://localhost:7071/api/GetAnalysisHistory
     ```
   - Limit parameter example:
     ```
     http://localhost:7071/api/GetAnalysisHistory?limit=5
     ```

---

## Deployment to Azure

1. **Sign in to Azure** via VS Code (`F1` → `Sign in to Azure`)  
2. **Create a Function App in Azure**  
   - Runtime: Python 3.12, OS: Linux, Hosting plan: Consumption  
   - Storage account: Create new or use existing  

3. **Add database connection string to Azure**  
   - Function App → Settings → Environment variables / Application settings  
   - Add `DATABASE_CONNECTION_STRING` with your Cosmos DB connection string  
   - Click Save  

4. **Deploy the updated function**  
   - VS Code: `F1` → `Azure Functions: Deploy to Function App`  
   - CLI: `func azure functionapp publish <your-function-app-name>`  

5. **Verify in Azure**  
   - Test `/api/TextAnalyzer` and `/api/GetAnalysisHistory` endpoints  
   - Check database in Azure Portal to confirm data is being saved

---

## Project Structure

- `/function_app.py` – Contains both **TextAnalyzer** and **GetAnalysisHistory** functions
- `/requirements.txt` – Python dependencies, including the database SDK
- `/local.settings.json` – Local environment variables (gitignored, contains secrets like connection strings)
- `/README.md` – This file with instructions and overview
- `/DATABASE_CHOICE.md` – Explains your database selection and justification
- `/DEMO.md` – Link to your demo video showing the working project