# Tutorial: Host an MCP Server on Azure Functions (Self-Hosted)

A self-hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro) server running on Azure Functions using Python and FastMCP. Self-hosted MCP servers run as [custom handlers](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers) in Azure Functions.

## Prerequisites

- [Visual Studio Code](https://code.visualstudio.com/) with these extensions:
  - [Azure Functions extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions)
  - [Azure Developer CLI extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.azure-dev)
- [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)
- [Azurite storage emulator](https://learn.microsoft.com/en-us/azure/storage/common/storage-install-azurite#install-azurite)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
- [uv](https://docs.astral.sh/uv/getting-started/installation/) (Python package manager)
- An Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account)

## Install uv (Python Package Manager)

[uv](https://docs.astral.sh/uv/) is a fast Python package manager used to manage dependencies.

### Install on Windows (PowerShell)

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Install on macOS/Linux

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Verify Installation

```shell
uv --version
```

### Install Project Dependencies

After installing uv, sync the project dependencies:

```shell
uv sync
```

This creates a `.venv` virtual environment and installs all packages from `pyproject.toml`.

## Install Azure Functions Core Tools

Azure Functions Core Tools (`func`) is required to run the MCP server locally.

### Install via npm (Recommended)

```shell
npm install -g azure-functions-core-tools@4 --unsafe-perm true
```

### Reinstall (if corrupted)

If the `func` command fails or triggers repeated downloads, the installation may be corrupted. To fix:

```shell
# 1. Uninstall the existing package
npm uninstall -g azure-functions-core-tools

# 2. (Windows) Clean up leftover files
Remove-Item -Path "$env:APPDATA\npm\node_modules\azure-functions-core-tools" -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "$env:APPDATA\npm\func*" -Force -ErrorAction SilentlyContinue

# 3. Reinstall
npm install -g azure-functions-core-tools@4 --unsafe-perm true
```

### Verify Installation

```shell
func --version
```

Expected output: `4.x.x` (e.g., `4.6.0`)

## Project Structure

| File | Description |
|------|-------------|
| `host.json` | Required by Azure Functions host to run the server as an MCP custom handler |
| `local.settings.json` | Required by Azure Functions Core Tools to run the server locally |
| `hello.py` | MCP server implementation using FastMCP |
| `pyproject.toml` | Python project dependencies |
| `.vscode/mcp.json` | VS Code MCP client configuration |

## Start the MCP Server Locally

### Why `uv run func start` fails

When Azure Functions Core Tools is installed globally via npm, the `func` command is added to your system PATH but is **not available inside the isolated `uv` environment**. Running `uv run func start` will fail with:

```
error: Failed to spawn: `func`
  Caused by: program not found
```

This happens because `uv run` creates an isolated Python environment that doesn't inherit globally installed npm commands.

### Solution: Use Full Path with uv (Recommended)

Get the full path to `func` and pass it to `uv run`:

```powershell
# PowerShell
$funcPath = (Get-Command func).Source; uv run $funcPath start
```

This command:
1. `(Get-Command func).Source` - Gets the full path to the globally installed `func` executable
2. `uv run $funcPath start` - Runs `func start` within the uv-managed Python environment

### Alternative: Run func directly

If you don't need uv's environment isolation, simply run:

```shell
func start
```

The server will start at `http://localhost:7071/`.

## Test the Server

1. Find the `.vscode` directory and open `mcp.json`. The editor should add the server's connection info.
2. Start the server by selecting the **Start** button above the server name.
3. When you connect to the server, you see the number of tools available above the server name.
4. Open Visual Studio Code Copilot chat in agent mode, then ask a question. For example: `Greet with #selfhostedmcp`
5. When Copilot requests to run a tool from the local MCP server, select **Allow**.
6. Disconnect from the server when you finish testing by selecting **Stop**, and `Ctrl+C` to stop running it locally.

> **Tip:** In the Copilot chat window, select the tool icon at the bottom to see the list of servers and tools available for the chat. Ensure the local MCP server is checked when testing.

## Available MCP Tools

### `greet`
Greet someone by name.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | No | The name to greet. Defaults to "World". |

**Example Response:**
```json
{"result": "Hello, World!"}
```

## Deploy to Azure

### Create the Function App

1. In the [Azure portal](https://portal.azure.com/), select **Create a resource** > **Get started** > **Create** under Function App.
2. Under **Select a hosting option**, choose **Flex Consumption** > **Select**.
3. Configure settings:
   - **Subscription**: Your subscription
   - **Resource Group**: Create or select a resource group
   - **Function App name**: Globally unique name
   - **Region**: Select a region near you
   - **Runtime stack**: Python
4. On the **Authentication** page, change Authentication type to **Managed identity for all resources**.
5. Select **Review + create**, then **Create**.

### Deploy the MCP Server Project

#### Step 1: Sign in to Azure

```shell
az login
```

#### Step 2: Add Required App Settings

```shell
# Enable MCP custom handler preview feature
az functionapp config appsettings set --name <function-app-name> --resource-group <resource-group-name> --settings "AzureWebJobsFeatureFlags=EnableMcpCustomHandlerPreview"

# Set Python path for dependencies
az functionapp config appsettings set --name <function-app-name> --resource-group <resource-group-name> --settings "PYTHONPATH=/home/site/wwwroot/.python_packages/lib/site-packages"
```

#### Step 3: Generate requirements.txt

Azure Functions requires `requirements.txt` for Python dependencies. Generate it from `pyproject.toml`:

```shell
uv pip compile pyproject.toml -o requirements.txt
```

> **Important:** Remove Windows-only packages from `requirements.txt` (e.g., `pywin32`) before deploying to Linux-based Azure Functions.

#### Step 4: Deploy Using Azure Functions Core Tools

```shell
func azure functionapp publish <function-app-name> --python
```

> **Note (Flex Consumption SKU):** Do NOT use `--build remote` flag as `SCM_DO_BUILD_DURING_DEPLOYMENT` is not supported on Flex Consumption plan. The default deployment handles Python package installation correctly.

#### Alternative: Deploy from VS Code

1. Open command palette (**F1**)
2. Run **Azure Functions: Deploy to Function App...**
3. Select your function app

### Example: Complete Deployment Commands (PowerShell)

Here's a complete example deploying to a function app named `SelfHostedMCPAzFunctionsDemo` in resource group `MCPDemo`:

```powershell
# Step 1: Sign in to Azure (with specific tenant if needed)
az login --tenant <your-tenant-id>

# Step 2: Add required app settings
az functionapp config appsettings set --name SelfHostedMCPAzFunctionsDemo --resource-group MCPDemo --settings "AzureWebJobsFeatureFlags=EnableMcpCustomHandlerPreview"

az functionapp config appsettings set --name SelfHostedMCPAzFunctionsDemo --resource-group MCPDemo --settings "PYTHONPATH=/home/site/wwwroot/.python_packages/lib/site-packages"

# Step 3: Generate requirements.txt from pyproject.toml
uv pip compile pyproject.toml -o requirements.txt

# Step 4: Deploy to Azure
func azure functionapp publish SelfHostedMCPAzFunctionsDemo --python
```

### Verify Deployment

After successful deployment, your MCP endpoint will be available at:
```
https://<function-app-name>.azurewebsites.net/mcp
```

## Remote MCP Server Authorization

### Disable Key-Based Authentication (Optional)

To use built-in server authorization, disable key-based authentication by adding to `host.json`:

```json
"customHandler": {
    ...
    "http": {
        "DefaultAuthorizationLevel": "anonymous"
    }
}
```

### Enable Built-in Authentication

1. Open the function app in Azure portal > **Settings** > **Authentication**
2. Select **Add identity provider** > **Microsoft**
3. Configure:
   - **App registration type**: Create new app registration
   - **Supported account types**: Current tenant - Single tenant
4. Under **Additional checks** > **Client application requirement**: Allow requests from specific client applications
5. Add the Visual Studio Code client ID: `aebc6443-996d-45c2-90f0-388ff96faa56`
6. Set **Restrict access**: Require authentication
7. Set **Unauthenticated requests**: HTTP 401 Unauthorized

### Connect with Access Key

If not using built-in authentication, the `mcp.json` should contain the Functions access key:

```json
{
  "servers": {
    "remote-mcp-server": {
      "type": "http",
      "url": "https://${input:functionapp-domain}/mcp",
      "headers": {
        "x-functions-key": "${input:functions-key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "functions-key",
      "description": "Functions App Key",
      "password": true
    },
    {
      "type": "promptString",
      "id": "functionapp-domain",
      "description": "The domain of the function app.",
      "password": false
    }
  ]
}
```

To find the access key: Azure portal > Function App > **Functions** > **App keys** > **Host keys** > `default`.

## Troubleshooting

- **`func` command not found**: Install Azure Functions Core Tools:
  ```shell
  npm install -g azure-functions-core-tools@4
  ```

- **`uv run func start` fails with "program not found"**: Use `func start` directly or provide the full path to `func`.

- **Server not deploying properly**: Ensure you add the required app settings (`AzureWebJobsFeatureFlags` and `PYTHONPATH`).

- **Connection issues**: Check the server output by selecting **More** > **Show Output** on the server name in VS Code.

## References

- [Tutorial: Host an MCP server on Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-mcp-tutorial?tabs=self-hosted&pivots=programming-language-python)
- [Azure Functions custom handlers](https://learn.microsoft.com/en-us/azure/azure-functions/functions-custom-handlers)
- [Model Context Protocol](https://modelcontextprotocol.io/)
