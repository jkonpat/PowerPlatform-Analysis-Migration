# Power Platform Analysis & Migration

This repository contains an automated workflow to extract Power Platform artifacts from the Default environment into source-controlled text files for analysis and migration planning.

## Overview

The [Extract Power Platform Artifacts workflow](../.github/workflows/extract-powerplatform.yml) discovers all components in the Default Solution, adds them to a temporary unmanaged "holding" solution called `DefaultSnapshot`, exports it, unpacks it to readable XML/JSON files, and commits the results to this repository.

**What gets extracted:**
- All component types from the Default environment including:
  - Entities (Tables) and their metadata
  - Canvas Apps
  - Workflows (Cloud Flows)
  - Web Resources
  - Plugin Assemblies
  - SDK Message Processing Steps
  - Environment Variables
  - Forms, Views, Charts
  - And more...

## Prerequisites

### 1. Azure AD Application Registration

You need to create an App Registration in Azure AD (Microsoft Entra ID) with permissions to access your Power Platform environment:

1. **Navigate to Azure Portal** → Azure Active Directory → App registrations
2. **Create a new registration:**
   - Name: `PowerPlatform-GitHub-Actions` (or your preferred name)
   - Supported account types: Accounts in this organizational directory only
   - Redirect URI: Leave blank
3. **Note the following values** (you'll need these for GitHub secrets):
   - **Application (client) ID**
   - **Directory (tenant) ID**
4. **Create a client secret:**
   - Go to "Certificates & secrets" → "Client secrets" → "New client secret"
   - Description: `GitHub Actions`
   - Expiration: Choose appropriate duration (recommend 12-24 months)
   - **Copy the secret value immediately** (you won't be able to see it again)
5. **API Permissions:**
   - Go to "API permissions" → "Add a permission"
   - Select "Dynamics CRM" (or "Common Data Service")
   - Select "Delegated permissions"
   - Check `user_impersonation`
   - Click "Add permissions"
   - **Grant admin consent** for your organization

### 2. Power Platform Application User

Create an application user in your Power Platform environment:

1. **Navigate to Power Platform Admin Center:** https://admin.powerplatform.microsoft.com
2. **Select your environment** (the one containing the Default solution)
3. **Settings** → **Users + permissions** → **Application users**
4. **New app user:**
   - Click "+ New app user"
   - Select the Azure AD app you created above
   - Business unit: Select your organization's root business unit
   - Security roles: Assign **System Administrator** (or a custom role with full solution privileges)
5. **Save**

### 3. GitHub Repository Secrets

Add the following secrets to your GitHub repository:

**Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret Name | Value | Example |
|-------------|-------|---------|
| `CLIENT_ID` | Application (client) ID from Azure AD | `12345678-1234-1234-1234-123456789abc` |
| `CLIENT_SECRET` | Client secret value from Azure AD | `abcXYZ123~_secretValue...` |
| `TENANT_ID` | Directory (tenant) ID from Azure AD | `87654321-4321-4321-4321-cba987654321` |
| `ENVIRONMENT_URL` | Your Dataverse environment URL | `https://orgname.crm.dynamics.com` |

**Finding your Environment URL:**
- Go to Power Platform Admin Center
- Select your environment
- Copy the **Environment URL** (format: `https://[org].crm[N].dynamics.com` or `https://[org].crm.dynamics.com`)
- Use the URL **without** trailing slash

## Running the Workflow

### Manual Trigger

The workflow is configured for manual execution only (no automatic triggers):

1. **Navigate to the Actions tab** in your GitHub repository
2. **Select "Extract Power Platform Artifacts"** from the left sidebar
3. **Click "Run workflow"** button (top right)
4. **Select the branch** (typically `main`)
5. **Click "Run workflow"** to start

The workflow will:
1. ✅ Authenticate to your Power Platform environment
2. 🔍 Discover all components in the Default Solution
3. 📦 Create/update the `DefaultSnapshot` unmanaged solution
4. ➕ Add all discovered components to the solution
5. 📤 Export the solution
6. 📂 Unpack to `solutions/DefaultSnapshot/` folder
7. 📋 Generate `docs/CATALOG.md` with component inventory
8. 💾 Commit and push changes to the repository

### Monitoring Execution

- **Workflow runs** are visible in the Actions tab
- **Execution time:** Typically 10-30 minutes depending on environment size
- **Logs:** Click on a run to see detailed step-by-step logs
- **Artifacts:** Unpacked solution files will appear in the `solutions/` folder

## Repository Structure

After a successful run, your repository will contain:

```
PowerPlatform-Analysis-Migration/
├── .github/
│   └── workflows/
│       └── extract-powerplatform.yml    # Main workflow
├── docs/
│   ├── README.md                        # This file
│   └── CATALOG.md                       # Auto-generated component index
├── solutions/
│   └── DefaultSnapshot/                 # Unpacked solution
│       ├── CanvasApps/                  # Canvas app sources
│       ├── Entities/                    # Table definitions
│       ├── EnvironmentVariables/        # Environment variables
│       ├── PluginAssemblies/           # Plugin code metadata
│       ├── SdkMessageProcessingSteps/  # Plugin step registrations
│       ├── WebResources/               # Web resources (HTML/JS/CSS/images)
│       ├── Workflows/                   # Cloud flows & classic workflows
│       └── Other/
│           └── Solution.xml             # Solution manifest
└── .gitignore                           # Excludes secrets and ZIPs
```

## Using Extracted Artifacts

### Analyzing with GitHub Copilot

Once extracted, you can use GitHub Copilot to:

- **Ask questions about your environment:**
  - "What canvas apps exist in this environment?"
  - "Show me all workflows that reference the Account table"
  - "Which web resources contain jQuery?"
  
- **Plan migrations:**
  - "How would I migrate this canvas app to a code-first approach?"
  - "Identify dependencies for the Contact table"
  - "What custom APIs are registered?"

- **Analyze patterns:**
  - "Find all plugins that run synchronously"
  - "List all environment variables and their types"
  - "Show security roles with elevated privileges"

### Viewing the Catalog

Open [docs/CATALOG.md](CATALOG.md) to see:
- Complete inventory of all components
- Organized by type (Tables, Apps, Flows, etc.)
- Direct links to each component's file
- Summary statistics

### Comparing Changes

Run the workflow periodically to track environment changes:

```bash
# View what changed between two dates
git log --oneline --since="2026-01-01" --until="2026-02-01" -- solutions/

# See detailed diff of a specific component
git diff HEAD~1 HEAD -- solutions/DefaultSnapshot/Entities/account.xml
```

## Troubleshooting

### Authentication Failures

**Error:** `AADSTS700016: Application not found in the directory`
- **Solution:** Verify the `CLIENT_ID` matches your Azure AD app registration

**Error:** `401 Unauthorized` when calling Dataverse API
- **Solution:** Ensure the application user is created in Power Platform Admin Center with proper security roles

### Component Addition Warnings

**Warning:** `Failed to add component [GUID]`
- **Common causes:**
  - System-managed components that cannot be added to solutions
  - Missing dependencies
  - Permissions issues
- **Impact:** Usually safe to ignore; workflow will continue with other components

### Export/Unpack Failures

**Error:** Solution export times out
- **Solution:** Large environments may need longer timeout; modify `max-async-wait-time` in workflow (currently 60 minutes)

**Error:** Unpack fails with parsing errors
- **Solution:** May indicate corrupted solution; try re-running the workflow

### No Changes Committed

If the workflow completes but no files appear:
1. Check workflow logs for errors during component discovery
2. Verify the Default solution has components (query in Power Apps maker portal)
3. Ensure the application user has read permissions on all component types

## Advanced Configuration

### Filtering Component Types

To extract only specific component types, modify the discovery step in the workflow to filter by `componenttype`:

```powershell
# Example: Only Canvas Apps (300) and Workflows (29)
$nextLink = "$baseUrl/solutioncomponents?`$filter=_solutionid_value eq $defaultSolutionId and (componenttype eq 300 or componenttype eq 29)&`$select=componenttype,objectid"
```

### Scheduled Runs

To run automatically on a schedule, add a `schedule` trigger to the workflow:

```yaml
on:
  workflow_dispatch:
  schedule:
    - cron: '0 2 * * 1'  # Every Monday at 2 AM UTC
```

### Multiple Environments

To extract from multiple environments:
1. Create separate secret sets (e.g., `DEV_CLIENT_ID`, `PROD_CLIENT_ID`)
2. Add workflow inputs to select environment
3. Parameterize the environment URL and credentials

## Security Best Practices

✅ **DO:**
- Rotate client secrets regularly (every 6-12 months)
- Use least-privilege roles when possible (instead of System Administrator)
- Review committed files before pushing to public repositories
- Use branch protection rules to require pull request reviews

❌ **DON'T:**
- Commit secrets or credentials to the repository
- Share client secret values in plain text (chat, email, tickets)
- Use personal user accounts for CI/CD (always use service principals)
- Grant application users more permissions than needed

## Support

For issues related to:
- **Workflow logic:** Open an issue in this repository
- **Power Platform CLI:** https://github.com/microsoft/powerplatform-build-tools
- **Power Platform Actions:** https://github.com/microsoft/powerplatform-actions
- **Dataverse API:** https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview

## Next Steps

After successful extraction:
1. ✅ Review the component catalog in [docs/CATALOG.md](CATALOG.md)
2. 🤖 Use GitHub Copilot to analyze components and plan migrations
3. 📝 Document migration decisions and strategies
4. 🔧 Begin implementing code-first services and agents
5. 🔄 Run the workflow periodically to track changes

---

**Last Updated:** February 3, 2026  
**Workflow Version:** 1.0
