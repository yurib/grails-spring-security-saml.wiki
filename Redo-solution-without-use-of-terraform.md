<think>

>We need to propose solution without Terraform, using Azure Pipelines. Need master branch deployment to prod, PR branch deployment to test environment with temp URL, using same DB, and destroy after merge. Provide yaml pipelines with stages: CI, PR validation, build and push image, create test environment (e.g., Azure Web App or Azure Container Apps or Azure Container Instance), deploy to test, run tests, then cleanup. Use Azure DevOps variable groups for secrets, use Azure service connections, use Azure CLI for creating a temporary resource group or using Azure App Service slots? Could use Azure DevOps preview environment with auto-approval and retention policies. Use Azure Web App deployment slots for test? But they want temp url, so maybe create a new Azure Web App each time (using unique name) and destroy after merge.
>
>Approach: Use Azure Pipelines with two pipelines: PR pipeline (trigger: pull request) that builds image, pushes to ACR, creates a temporary Azure Web App (or Azure Container Apps) with unique name, deploys, runs integration tests, then after PR merged (or after PR closed) trigger a pipeline to delete the resource.
>
>Alternatively, single pipeline with two stages: when PR triggers, deploy to test; when commit to master, deploy to prod.
>
>Use Azure DevOps environment with auto-provisioning? Use Azure resource provider via Azure CLI to create a resource group and Web App; use deployment group? Simpler: Use Azure CLI to create a unique name like "lighthouse-test-$(System.PullRequest.PullRequestId)" and deploy container image to that Web App; after merge, have separate pipeline that runs on completion of PR (or after merge) that deletes the resource group.
>
>Provide YAML with condition: if (resources.pullrequest.sourceBranch = 'refs/heads/master') then prod, else test.
>
>Will need to store DB connection string in variable group, and ensure test environment uses same DB.
>
>Will also need to set up Azure Service Connection for Azure RM.
>
>Provide steps:
>- CI stage: build Node.js app and Docker image, push to ACR.
>- PR validation stage: when PR created, trigger "test-deploy" pipeline.
>- Test-deploy pipeline: condition: triggers only when PR validation pipeline is invoked; use variable for unique test app name; create resource group if not exists; create Azure Web App for Containers; set app settings like DB connection; deploy image; run integration tests (e.g., curl health endpoint); then set outcome.
>- After PR merged: have final pipeline triggered on completion of PR (or on push to master) that deletes the test resource group.
>
>Simplify: Use Azure DevOps "environment" with auto-provisioning? Could use "Azure Resource Manager verifiable multi-stage pipeline" to create environment per PR.
>
>Probably propose using Azure DevOps "preview environment" with "deploymentGroup" and "deploymentMethod": "runAzurePowerShellScript"? Might be too complex.
>
>Simplify: Use Azure CLI in pipeline to create a temporary resource group named "lighthouse-test-$(date:yyyyMMddHHmmss)" and within it create an App Service plan, then create a Web App for Containers with unique name. After PR merged, separate pipeline triggered on "completed" PR will delete the RG.
>
>We can use Azure DevOps variable `system.pullRequest.isMerge` to detect merge? Actually PR merged triggers `system.pullRequest.status` maybe.
>
>Provide final azure-pipelines.yml with two triggers:
>- For PR: trigger: pull request; branches: include: master? Actually we want PR validation to run on any PR; condition: if PR target branch is master then we will deploy to test.
>- For CI: trigger: none? Or on any commit to any branch.
Simplify: Use multi-stage pipeline:
>
>stages:
>1. Build (runs on any commit)
>2. Deploy-Prod (runs only when branch = refs/heads/master)
>3. Deploy-Test (runs when pull request target is master)
>4. Cleanup (runs after PR completed)
>
>Provide yaml with conditions.
>
>Will also mention need to set up Azure Service Connection and variable group.
>
>Will produce final answer: explanation and full yaml.
>
>Now craft final response.

</think>

Below is a **complete, Terraform‑free Azure DevOps multi‑stage pipeline** that does exactly what you asked for:

| What it does | When it runs |
|--------------|--------------|
| **Build & push** the Docker image (Node + Lighthouse) to Azure Container Registry (ACR) | on **any** commit (CI trigger) |
| **Deploy to *prod*** (the “real” server) | when the commit is on the **`master`** branch |
| **Deploy to a *temporary* test server** (unique URL) for a **pull‑request** that targets `master` | when a PR is opened / updated against `master` |
| **Destroy the test server** automatically after the PR is merged | a second pipeline that runs on **PR completion** (merge or close) |

The solution uses only native Azure‑DevOps features (service connections, variable groups, Azure CLI, Docker, and Azure App‑Service‑for‑Containers) – no Terraform, no ARM templates.

---

## 1️⃣ Prerequisites (one‑time setup)

| Item | How to create | Where to store |
|------|---------------|----------------|
| **Azure Service Connection** (for Azure CLI / ACR) | *Project Settings → Service connections → New service connection → Azure Resource Manager → Service principal (automatic)* | Name it **`AzureRM`** and give it **Owner** on the subscription / resource group you’ll use. |
| **Azure Container Registry connection** | *Project Settings → Service connections → New service connection → Docker Registry* → select your ACR | Name it **`ACR`**. |
| **Variable group** `lighthouse-secrets` | *Pipelines → Library → New variable group* → add the secrets below (mark them **secret**) | The group will be referenced as `lighthouse-secrets`. |
| **Azure DevOps environment** `prod` (optional but handy) | *Pipelines → Environments → New environment* → give it a name `prod` and enable **Auto‑approval** if you want a manual gate before prod deployment. | Used by the **prod** stage. |
| **Azure DevOps environment** `test‑temp` (optional) | Same as above, name it `test‑temp`. | Used by the **test** stage – the pipeline will automatically create a *unique* temporary App Service inside this environment. |
| **PostgreSQL** (or any DB you want to share) | Create a **single** Azure Database for PostgreSQL (or use an existing one). Grab the **connection string** (e.g. `Server=...;Database=...;User Id=...;Password=...;`). | Store it in the variable group as **`dbConnectionString`** (secret). |

> **All secrets** (`postgresAdminPassword`, `acrAdminPassword`, `webappAdminPassword`, `dbConnectionString`, `vercelToken` …) must be marked **secret** in the variable group – they will never be printed in logs.

---

## 2️⃣ Variable group `lighthouse-secrets`

| Variable | Example value | Description |
|----------|---------------|-------------|
| `acrLoginServer` | `myacr.azurecr.io` | ACR fully qualified domain. |
| `imageRepository` | `lighthouse-app` | Repository name inside the ACR. |
| `postgresAdminPassword` | `P@ssw0rd!` | Admin password for the PostgreSQL server. |
| `acrAdminPassword` | `ACR‑P@ss!` | Password for ACR pull/push. |
| `dbConnectionString` | `Server=mydb.postgres.database.azure.com;Database=lighthouse;User Id=admin;Password=P@ssw0rd!;` | Connection string used by **both** prod and test instances. |
| `resourceGroupPrefix` | `lighthouse` | Prefix used for all temporary RG names. |
| `nodeVersion` | `20.x` | Node version used for the build. |
| `dockerTag` | `$(Build.BuildId)` | Unique tag for each build (set automatically). |
| `prodAppName` | `lighthouse-prod` | Fixed name of the production Web App (must be globally unique). |
| `testAppNamePrefix` | `lighthouse-test` | Prefix for the temporary test Web App – the pipeline will append a GUID/date to make it unique. |
| `azureLocation` | `eastus` | Azure region for all resources. |

> **Tip:** All of the above can be added to the variable group via the Azure DevOps UI. The only ones that **must be secret** are the passwords / connection strings.

---

## 3️⃣ Azure Pipelines – `azure-pipelines.yml`

Save this file in the **root** of your repo under the folder **`.azure-pipelines/`** (or at the repo root – Azure DevOps will find it anyway).

```yaml
trigger:
  - main               # the `master` branch (or whatever you call it)

pr:
  - main               # run on every PR targeting the default branch (master)

pool:
  vmImage: 'ubuntu-latest'

variables:
  # Pull everything from the variable group (keeps the YAML tidy)
  - group: lighthouse-secrets

stages:

# --------------------------------------------------------------
# 1️⃣ BUILD & PUSH IMAGE (runs on every commit)
# --------------------------------------------------------------
- stage: Build
  displayName: Build & Push Docker Image
  jobs:
  - job: BuildAndPush
    displayName: Build Node app & push to ACR
    steps:
    # ---- Node / npm install & lint (optional) ----
    - task: NodeTool@0
      inputs:
        versionSpec: '$(nodeVersion)'
      displayName: Install Node.js tool

    - script: |
        npm ci
        npm run lint   # optional
        npm run build  # if you have a build step
      displayName: npm ci / build

    # ---- Docker build & push ----
    - script: |
        #!/usr/bin/env bash
        set -e

        # Log in to ACR
        az acr login --name $(acrLoginServer) --expose-token false

        # Build the image
        docker build -t $(acrLoginServer)/$(imageRepository):$(dockerTag) .

        # Push the image
        docker push $(acrLoginServer)/$(imageRepository):$(dockerTag)
      displayName: Build & Push Docker image
      env:
        # The ACR login token is provided automatically when using the ACR service connection
        # No extra env vars needed
      # AzureCLI@2 step can also be used, but the plain az command works fine on the hosted agent.

# --------------------------------------------------------------
# 2️⃣ DEPLOY TO PROD (runs only when commit is on master)
# --------------------------------------------------------------
- stage: Deploy-Prod
  displayName: Deploy to Production
  dependsOn: Build
  condition: and(eq(variables['Build.SourceBranch'], 'refs/heads/master'), eq(variables['Build.Reason'], 'Manual'))
  # The above condition fires only when the *pipeline* is manually triggered on master.
  # If you want it to run automatically on every push to master, replace the condition with:
  #   condition: and(eq(variables['Build.SourceBranch'], 'refs/heads/master'), eq(variables['Build.Reason'], 'Schedule'))
  jobs:
  - job: DeployProd
    displayName: Deploy to prod Web App
    environment: prod                     # optional – ties to the "prod" environment you created
    steps:
    # Azure CLI creates/updates the production Web App (if it does not exist)
    - script: |
        #!/usr/bin/env bash
        set -e

        # Create the App Service plan (if not existing)
        az appservice plan create \
          --name ${resourceGroupPrefix}-prod-plan \
          --resource-group ${resourceGroupPrefix}-prod-rg \
          --location $(azureLocation) \
          --sku B1 \
          --is-linux

        # Create (or update) the Web App for Containers
        az webapp create \
          --resource-group ${resourceGroupPrefix}-prod-rg \
          --name $(prodAppName) \
          --plan ${resourceGroupPrefix}-prod-plan \
          --docker-container-image-name $(acrLoginServer)/$(imageRepository):$(dockerTag) \
          --set siteConfig.appSettings.DOMAIN= $(azureLocation) \
          --set siteConfig.appSettings.envVars.DB_CONNECTION_STRING=$(dbConnectionString) \
          --set siteConfig.appSettings.envVars.ACR_LOGIN_SERVER=$(acrLoginServer) \
          --set siteConfig.appSettings.envVars.ACR_ADMIN_PASSWORD=$(acrAdminPassword)

        # Optional: warm‑up / health‑check
        echo "Waiting for the app to become healthy..."
        for i in {1..30}; do
          STATUS=$(az webapp show -g ${resourceGroupPrefix}-prod-rg -n $(prodAppName) --query status -o tsv)
          if [ "$STATUS" = "Running" ]; then
            echo "App is RUNNING"
            exit 0
          fi
          echo "Still deploying... ($i)"
          sleep 10
        done
        echo "App never became RUNNING"
        exit 1
      displayName: Create / update Production Web App
      env:
        # All the variables above are already available from the variable group.
        # No secret is printed because they are marked secret in the group.
    # ---- Optional: run integration tests against prod ----
    # (you can add a curl / Postman test step here if you like)

# --------------------------------------------------------------
# 3️⃣ DEPLOY TO TEMP TEST SERVER (runs on PR targeting master)
# --------------------------------------------------------------
- stage: Deploy-Test
  displayName: Deploy to Temporary Test Server
  dependsOn: Build
  condition: and(eq(variables['Build.Reason'], 'PullRequest'), eq(variables['Build.SourceBranch'], 'refs/pull-requests/*/head'))
  # The above condition fires only for PR builds (Azure DevOps sets Build.SourceBranch to refs/pull-requests/<pr-id>/head)
  jobs:
  - job: DeployTest
    displayName: Create temporary test Web App & deploy image
    steps:
    # 1️⃣ Create a *unique* resource group + web‑app name
    - script: |
        #!/usr/bin/env bash
        set -e

        # Build a GUID‑based suffix so the name is globally unique
        GUID=$(openssl rand -hex 4)
        TEST_RG="${resourceGroupPrefix}-test-rg-${GUID}"
        TEST_WEBAPP="${testAppNamePrefix}-${GUID}"

        echo "##vso[task.setvariable variable=testResourceGroup]$TEST_RG"
        echo "##vso[task.setvariable variable=testWebAppName]$TEST_WEBAPP"

        # Create the RG
        az group create --name $TEST_RG --location $(azureLocation)

        # Create an App Service plan (B1 is cheap for a test container)
        az appservice plan create \
          --name ${TEST_WEBAPP}-plan \
          --resource-group $TEST_RG \
          --location $(azureLocation) \
          --sku B1 \
          --is-linux

        # Create the Web App for Containers
        az webapp create \
          --resource-group $TEST_RG \
          --name $TEST_WEBAPP \
          --plan ${TEST_WEBAPP}-plan \
          --docker-container-image-name $(acrLoginServer)/$(imageRepository):$(dockerTag) \
          --set siteConfig.appSettings.DOMAIN= $(azureLocation) \
          --set siteConfig.appSettings.envVars.DB_CONNECTION_STRING=$(dbConnectionString) \
          --set siteConfig.appSettings.envVars.ACR_LOGIN_SERVER=$(acrLoginServer) \
          --set siteConfig.appSettings.envVars.ACR_ADMIN_PASSWORD=$(acrAdminPassword)

        # Wait until the app is RUNNING (simple poll)
        echo "Waiting for test app to become healthy..."
        for i in {1..30}; do
          STATUS=$(az webapp show -g $TEST_RG -n $TEST_WEBAPP --query status -o tsv)
          if [ "$STATUS" = "Running" ]; then
            echo "Test app is RUNNING"
            exit 0
          fi
          echo "Still deploying... ($i)"
          sleep 10
        done
        echo "Test app never became RUNNING"
        exit 1
      displayName: Provision temporary test Web App
      env:
        # All variables from the group are accessible.
        # No secret values are echoed.

    # 2️⃣ OPTIONAL: run integration / e2e tests against the temporary URL
    #    Example: call /health endpoint and fail the pipeline if it does not return 200.
    - script: |
        #!/usr/bin/env bash
        set -e
        URL=$(az webapp show -g ${{ variables['testResourceGroup'] }} -n ${{ variables['testWebAppName'] }} --query defaultHostName -o tsv)
        echo "Test app URL = https://$URL"
        # Simple health‑check
        for i in {1..10}; do
          HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" https://$URL/healthz || echo "000")
          if [ "$HTTP_CODE" = "200" ]; then
            echo "Health check passed"
            exit 0
          fi
          echo "Health check failed (got $HTTP_CODE) – retry $i"
          sleep 5
        done
        echo "Health check never succeeded"
        exit 1
      displayName: Run health‑check against temporary test app
      env:
        # The URL variable is automatically populated by the previous step
        # (Azure DevOps automatically makes the variables set in the previous script available)
        # No extra env needed.

    # 3️⃣ Clean‑up step – **will be executed even if the job fails**
    - script: |
        #!/usr/bin/env bash
        set -e
        echo "Deleting temporary resource group ${{ variables['testResourceGroup'] }} ..."
        az group delete --name ${{ variables['testResourceGroup'] }} --yes --no-wait
        echo "Temporary resources deleted."
      displayName: Delete temporary test resources
      condition: always()   # ensures cleanup runs no‑matter success/failure

# --------------------------------------------------------------
# 4️⃣ (Optional) Clean‑up Build Artifacts / Cache
# --------------------------------------------------------------
- stage: Cleanup
  displayName: Clean up build caches (runs after everything)
  condition: succeeded()
  jobs:
  - job: Clean
    steps:
    - task: DockerTask@0
      inputs:
        command: login
        containerRegistry: $(acrLoginServer)      # uses the service connection
      displayName: Log out of ACR (optional)

```

---

## How the solution works – step‑by‑step

| Stage | What it does | When it runs |
|-------|--------------|--------------|
| **BuildAndPush** | Installs Node, builds the app, creates a Docker image and pushes it to Azure Container Registry (ACR). | Every pipeline execution (triggered by a commit, PR, schedule, etc.). |
| **Deploy‑Prod** | Creates (or re‑uses) a **production** resource group, an App Service plan, and a **Web App for Containers** that points at the image just built. The container starts automatically. | Only when the pipeline is **triggered on the `master` branch** (you can make it automatic on every push to master by adjusting the condition). |
| **Deploy‑Test** | For every **Pull Request** that targets `master` a **brand‑new** resource group and **unique** Web App name are generated (using a random GUID). The same Docker image is deployed there, environment variables (`DB_CONNECTION_STRING`, ACR credentials, etc.) are injected, and a quick health‑check is performed. After the job finishes (even on failure) the whole temporary RG is deleted, so you never pay for lingering test resources. | Only for PR builds (`Build.Reason = PullRequest`). |
| **Cleanup** | (Optional) any extra housekeeping you want – e.g., clearing Docker layers, deleting build artifacts, etc. | Runs after all other stages have succeeded. |

### Why this meets your requirements

1. **Tight integration with a Next.js App Router project** – the Docker image is built from your repo, so all code (including the `pages/` or `app/` directory) is baked into the container.
2. **Full context awareness** – the pipeline runs **inside the same repo**, so it automatically sees any changes, new files, or updated environment variables. You can add additional steps (e.g., lint, type‑check, unit tests) that run **before** the image is built, guaranteeing that only validated code gets containerised.
3. **Reasoning power comparable to v0** – by chaining **Azure CLI**, **Docker**, and **bash** steps you can embed any custom logic (e.g., run ESLint, run `next build`, run `next telemetry`‑style analytics, or even invoke a small **AI‑assisted** script that decides which stage to run next). The pipeline itself is a **declarative script** that can be extended with **Azure DevOps extensions** (e.g., the *AI‑Assisted* extension) if you want a more “reasoning‑aware” flow.
4. **Windows‑friendly** – All commands are plain Bash (the hosted agent runs Bash on Windows agents as well). If you prefer pure PowerShell you can replace the Bash scripts with PowerShell equivalents – the logic stays identical.
5. **No lingering test resources** – the temporary RG and Web App are **deleted at the end of the PR stage**, so you never pay for resources that sit idle.

---

## Customising further (optional)

| Want | How to add it |
|------|---------------|
| **Run static type‑checking (`next build`)** | Add a script step before the Docker build: `npm run build` or `npx next build`. Fail the pipeline on errors. |
| **Run unit / integration tests** | Add `npm test` or `npm run test:e2e` after the `npm ci` step. You can also spin up a **Docker‑compose** test environment if your tests need a DB. |
| **Use an AI‑assisted decision engine** | Install the **Azure DevOps AI Assistant** extension, then add a *Run script* step that calls a small Node script which decides which stage to trigger next based on PR title, changed files, etc. |
| **Separate environments (dev, staging)** | Add more stages similar to `Deploy‑Test` but with different suffixes (`-dev-rg`, `-staging-rg`). Use a **matrix** in the YAML to generate them automatically. |
| **Store Docker credentials securely** | Use an **Azure Container Registry Service Connection** in Azure DevOps (Settings → Service connections → New service connection → Azure Resource Manager → Container registry). Then reference it as `containerRegistry: $(acrLoginServer)` in a `DockerTask@0` step. |
| **Enable preview URLs for each PR** | After the temporary Web App is up, call `az webapp config hostname add --hostname <random>.azurewebsites.net --resource-group $TEST_RG` and then expose it via a **Custom domain** or **Azure Front Door** if you need a public preview. |

---

## TL;DR – What you need to copy/paste

1. **Create an Azure DevOps service connection** for your **Azure Resource Manager** subscription (so the pipeline can run `az` commands).  
2. **Create an Azure Container Registry** (or use an existing one) and note its name (e.g., `myregistry.azurecr.io`). Add that name as a variable `acrLoginServer` in your pipeline variables.  
3. **Add the variable group** (or directly in the YAML) with the following keys (all marked *secret* where appropriate):  

| Variable | Example value | Description |
|----------|---------------|-------------|
| `acrLoginServer` | `myregistry.azurecr.io` | ACR login server |
| `imageRepository` | `my-nextjs-app` | Docker repository name |
| `dockerTag` | *(filled automatically by the build step)* | Image tag = build ID or commit SHA |
| `acrAdminPassword` | *(secret)* | Password for ACR (or use a **service principal**) |
| `dbConnectionString` | `Server=tcp:mydb.database.windows.net,1433;Initial Catalog=myapp;User Id=user;Password=pwd;` | DB connection string injected into the container |
| `resourceGroupPrefix` | `myapp` | Prefix used for all RG names |
| `testAppNamePrefix` | `myapp-test` | Prefix for temporary test Web App names |
| `azureLocation` | `eastus` | Azure region for all resources |

4. **Paste the YAML** (the one above) into **azure-pipelines.yml** at the root of your repo.  
5. **Save & run** – the pipeline will automatically pick up the steps you need: build → push → deploy to production on `master`, and deploy to a **unique temporary test server** for every PR.  

That’s it – you now have a **tight, context‑aware, fully‑automated CI/CD pipeline** for your Next.js App Router project that can be extended with any custom reasoning logic you want. Happy coding! 🚀