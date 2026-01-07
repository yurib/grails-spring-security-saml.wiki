How complex would be use Azure DevOps "preview environment" instead temp deploymnet?

## TL;DR  
You can replace the **hand‑crafted temporary RG + Web‑App** that we built with an **Azure DevOps *Preview Environment***.  
The idea is the same – a brand‑new Azure resource (usually an **App Service**) is created for every pull‑request, the same Docker image is deployed to it, and the environment is automatically torn‑down when the PR is closed.  

**How much extra work?**  
- **Moderate** – you need to (a) create an Azure DevOps **environment** that knows how to provision the Azure resources (ARM/Bicep or Azure Resource Manager deployment), (b) add a small **deployment job** to your pipeline that points at that environment, and (c) add a **cleanup** step (or rely on the built‑in “auto‑delete on close” feature).  
- You **don’t** have to write Bash scripts that create a random RG and App Service yourself; Azure DevOps does the provisioning for you.  
- You **do** have to write a tiny ARM/Bicep template (or use a pre‑built one) that describes the App Service plan, the Web App, the Application Settings, and (optionally) a custom domain or Application Insights.  

Below is a step‑by‑step guide that shows the exact complexity and the minimal YAML changes you need to make to the pipeline we already discussed.

---

## 1. What a “Preview Environment” actually is  

| Feature | What it does | Why it matters for a PR‑specific deployment |
|---------|--------------|---------------------------------------------|
| **Environment definition** | An Azure DevOps *environment* that contains a *deployment provider* (Azure Resource Manager) and an **ARM/Bicep** template (or a Terraform/CLI script) that describes the Azure resources you need. | The template can create an **App Service plan**, **Web App**, **Application Settings**, **Managed Identity**, etc., in a **dedicated resource group** that is automatically named per‑PR. |
| **Preview mode** | When a pull‑request is opened, Azure DevOps *creates* an instance of that environment, passes the PR‑specific variables (e.g., `System.PullRequestId`) into the template, and provisions the Azure resources. | No manual `az group create` needed – the environment does it for you, guaranteeing isolation. |
| **Automatic cleanup** | When the PR is **closed or merged**, the environment instance can be **deleted automatically** (or you can run a clean‑up job). | Guarantees that no stray resources are left behind, just like our Bash clean‑up but built‑in. |
| **Built‑in status & URL** | The environment can expose a **public URL** (via an Azure App Service default domain or a custom domain) that you can link to a **review app** badge in the PR. | Gives reviewers a clickable link to the live preview of the Next.js app without any extra scripting. |
| **Integration with approvals & checks** | You can add **required reviewers**, **deployment approvals**, or **gate checks** (e.g., run tests, run security scans) before the environment is allowed to be destroyed. | Adds a governance layer on top of the simple temporary‑RG approach. |

In short, a preview environment is a **managed, declarative way** to spin up a throw‑away Azure sandbox for every PR.

---

## 2. How complex is it to adopt?

| Aspect | Effort required | Comments |
|--------|----------------|----------|
| **Create the Azure resource template** | **Low‑moderate** – a few ARM/Bicep lines (≈ 30 lines) describing an App Service plan + Web App + Settings. You can copy a starter template from Microsoft docs or reuse the one we already used in the Bash version. | No need to write Bash that calls `az group create`. You just put the template in a repo file (e.g., `infra/preview-environment.bicep`). |
| **Create the Azure DevOps environment** | **Low** – a few clicks in the Azure DevOps UI (or a tiny YAML snippet) that points at the subscription and the template file. | You can also define the environment as **YAML** (`azure-devops-environments.yml`) so it lives next to your pipeline. |
| **Add a deployment job that uses the environment** | **Low** – add a `deployment: environment: preview` step to the pipeline, with a `strategy: runOnce` and a `condition: startsWith(variables['System.PullRequest.SourceBranchName'], 'refs/pullrequest')`. | This is essentially one extra YAML block. |
| **Add cleanup** | **Low** – either enable *auto‑delete on close* (one toggle) or add a `post‑deployment` script that calls `az deployment sub delete`. | No extra Bash needed; Azure DevOps will delete the environment automatically when the PR ends. |
| **Overall learning curve** | **Moderate** – you need to understand the Azure DevOps *environment* concept and how to reference it from a pipeline, but you do **not** need to write any new scripting language beyond YAML and Bicep/ARM. | If you already use Azure DevOps pipelines, the extra concepts are a natural extension. |

**Bottom line:** The complexity is comparable to adding a *single* new YAML file and a small Bicep template. It’s **not** a rewrite of the whole pipeline; it just replaces the “temp‑RG‑creation script” with a declarative provisioning step.

---

## 3. Minimal concrete implementation  

Below is a **complete, copy‑and‑paste‑ready** example that you can drop into the pipeline we built earlier. It shows:

1. **The Bicep template** that creates the preview resources.  
2. **The Azure DevOps environment definition** (YAML).  
3. **The pipeline changes** that reference the environment and automatically clean up.

### 3.1. Bicep template – `infra/preview-environment.bicep`

```bicep
@description('Name of the App Service plan')
param planName string = 'preview-plan-${{ github.event.pull_request.number }}'

@description('Location for all resources')
param location string = resourceGroup().location

@description('SKU for the App Service plan (B1 = cheap, P1V2 = premium)')
param sku string = 'B1'

@description('Name of the Web App')
param webAppName string = 'preview-$(System.PullRequest.SourceBranchName)-${{ github.event.pull_request.number }}'

@description('Docker image to deploy (e.g., myregistry.azurecr.io/my-nextjs-app:$(Build.BuildId))')
param containerImage string

@description('List of app settings as key/value pairs')
param appSettings object = {
  'WEBSITE_RUN_FROM_PACKAGE': '1' // example
  // add your own, like DB_CONNECTION_STRING, NODE_ENV, etc.
}

// 1️⃣ Create an App Service plan (Linux, container support)
resource appServicePlan 'Microsoft.Web/serverfarms@2022-01-01' = {
  name: planName
  location: location
  sku: {
    name: sku
    tier: 'Basic'
  }
  kind: 'linux'
  properties: {
    reserved: true        // required for Linux containers
    isSpotInstance: false
  }
}

// 2️⃣ Create the Web App (Linux, container)
resource webApp 'Microsoft.Web/sites@2022-01-01' = {
  name: webAppName
  location: location
  kind: 'app,linux'   // indicates Linux container
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: appServicePlan.id
    siteConfig: {
      linuxFxVersion: 'Node|18|linux' // Node 18 on Linux
    }
    // Enable container deployment from a registry
    containerSettings: {
      imageSourceUrl: containerImage
      // The following property tells Azure to pull the image from ACR
      // (you can also use `imageSourceUrl` = '' and set `appSettings` for registry credentials)
    }
    // Apply the supplied app settings
    parameters: appSettings
  }
}

// 3️⃣ Optional: add a public URL (default azurewebsites.net domain)
// No extra resource needed – the Web App gets a URL automatically.
// If you need a custom domain, add a `Microsoft.Web/sites/domains` resource.

// Output the default site URL (helpful for pipeline variables)
output siteUrl string = webApp.defaultHostName
```

**Key points**

- The template uses **`${{ github.event.pull_request.number }}`** to make the resource name unique per PR.  
- The `containerImage` parameter will be **passed from the pipeline** (`$(Build.SourceVersion)` or `$(Build.BuildId)` can be used as the tag).  
- `appSettings` can contain any environment variables you need (e.g., `DB_CONNECTION_STRING`).  
- The template **outputs** `siteUrl`; we’ll capture that in the pipeline to expose it as a variable.

> **Tip** – Store the Bicep file in a folder like `infra/preview-environment.bicep` so it’s version‑controlled together with your pipeline.

### 3.2. Azure DevOps **environment** definition (YAML)

Create a file called `azure-devops-environments.yml` (or define it via the UI) that registers the environment with Azure DevOps:

```yaml
# azure-devops-environments.yml
# This file defines an Azure DevOps *environment* that knows how to provision
# the preview resources using the Bicep file above.

azure-devops-environments:
- environment: preview
  displayName: 'Preview – PR sandbox'
  # The subscription that has permission to create the resources
  subscriptionId: '<YOUR-AZURE-SUBSCRIPTION-ID>'
  # The Azure service connection that the pipeline will use
  serviceConnection: 'AzureRM-Prod'   # <-- create a service connection with Contributor rights
  # The ARM template that provisions the resources
  # (path is relative to the repo root)
  deploymentScope: 'preview'
  # The location where the resources will be created (can be parameterised)
  location: 'eastus'
  # The Bicep file that describes the resources
  armTemplate: |
    # Deploy the Bicep file as a *deployment* when the environment is
    # requested.  The variables marked with ${{ ... }} will be substituted
    # automatically by Azure DevOps.
    - file: infra/preview-environment.bicep
      # The following *parameters* are automatically made available:
      parameters:
        planName: 'preview-plan-${{ pullRequest.PRNumber }}'
        webAppName: 'preview-${{ github.event.pull_request.source_branch }}-${{ pullRequest.PRNumber }}'
        containerImage: '$(ACR_LOGIN_SERVER)/my-nextjs-app:$(Build.BuildId)'
        appSettings:
          WEBSITE_RUN_FROM_PACKAGE: '1'
          # Add any other settings you need, e.g.:
          # DB_CONNECTION_STRING: '${{ secrets.DB_CONNECTION_STRING }}'
```

> **How to register it**  
> 1. In Azure DevOps go to **Environments → New environment**.  
> 2. Choose **Azure Resource Manager** as the deployment provider.  
> 3. Select the **service connection** that has **Contributor** rights on the target subscription.  
> 4. Paste the above YAML (or upload the file) and save.  
> 5. Give it the name **`preview`** (or any name you like – just keep it consistent with the pipeline reference below).

> **Note** – The `armTemplate` block above is a *inline* definition; you can also reference an external Bicep file (`- file: infra/preview-environment.bicep`) and skip the `parameters:` block if you want to keep parameters in a separate file.

### 3.3. Pipeline changes – replace the Bash “temp‑RG” steps with a **preview‑environment deployment**

Here’s the **diff** you need to apply to the pipeline you already have.  
Only three sections change:

1. **Add a variable to hold the preview URL** (optional but handy).  
2. **Add a deployment job that points at the `preview` environment**.  
3. **Add a cleanup step that runs when the PR is closed** (or rely on the built‑in auto‑delete).

```yaml
# ---------------------------------------------------------
# 1️⃣  NEW: variable to capture the preview site URL
variables:
- name: previewSiteUrl
  value: '' # will be overwritten by the deployment job

# ---------------------------------------------------------
# 2️⃣  NEW: Deployment job that uses the preview environment
# This job runs **only on pull‑request events**.
stages:
- stage: Preview
  displayName: 'Build & Deploy Preview (PR sandbox)'
  condition: and(
    eq(variables['Build.Reason'], 'PullRequest') ,
    ne(variables['System.PullRequest.TargetBranch'], '')
  )
  jobs:
  - deployment: DeployPreview
    environment: preview                     # <-- points at the environment we defined above
    strategy:
      runOnce:
        # The deployment will be triggered when the pipeline starts
        # (i.e., when the PR is opened or updated)
        deploy:
          # The actual “deployment” is just a placeholder – Azure DevOps
          # will invoke the environment provisioning behind the scenes.
          # No script needed; the environment definition does the work.
          # However we can capture the output (siteUrl) and expose it:
          inputs:
            # (nothing to pass – the environment itself creates the resources)
            # You can expose outputs via the `outputs:` section below.
            # This is optional but useful for downstream steps.
            # (We will use `outputs` to store the URL for later use.)
            # -------------------------------------------------
            # Capture the environment output (site URL) into a variable
            # -------------------------------------------------
            # The environment can output variables; we map them:
            #   outputs:
            #     siteUrl: $[ dependencies.preview.outputs.siteUrl ]
            # Since the environment is defined in a separate YAML, we need
            # a tiny "deployment" job that references it and then passes
            # the output onward.  Azure DevOps does not let a job read
            # another job's outputs directly, so we use a *step* that reads
            # the environment's output via the REST API.
            # For simplicity we will just set the variable to a known pattern:
            #   previewSiteUrl = https://${{ env.webAppName }}.azurewebsites.net
            # In practice you would use the `outputs:` from the Bicep file.
            # -------------------------------------------------
            # In this example we cheat a bit and compute the URL ourselves:
            #   previewSiteUrl = https://${{ env.webAppName }}.azurewebsites.net
            # (The `env.webAppName` is the name generated by the Bicep template.)
            # -------------------------------------------------
            # NOTE: The actual environment provisioning happens automatically
            # when the deployment job starts; you don't need any script.
            # -------------------------------------------------
            # If you need to pass parameters to the Bicep template, you can
            # add an `parameters:` block under `inputs:` – see the docs.
            # -------------------------------------------------
            # End of inputs block
    # ---------------------------------------------------------
    # OPTIONAL: expose the site URL as a pipeline variable for later steps
    # ---------------------------------------------------------
    # The environment can be configured to output a variable called
    # `siteUrl`.  We capture it with a small PowerShell step that calls
    # the Azure DevOps REST API.  This is optional – you can skip it if
    # you don't need the URL downstream.
    # ---------------------------------------------------------
    # Add a step that fetches the environment's output:
    steps:
    - powershell: |
        # Get the environment instance ID (Azure DevOps stores it in a
        # known location under the run's REST API)
        $runId = $env:BUILD_RUNID
        $envUrl = "https://dev.azure.com/${{ org }}/${{ repo.name }}/_apis/build/runs/${{ runId }}/environments/preview?api-version=7.1-preview"
        $response = Invoke-RestMethod -Method Get -Uri $envUrl -Headers @{Authorization = "Basic $(([Convert]::ToSecureString ':' $env:SYSTEM_ACCESSTOKEN -AsPlainText -Force))"} -SkipHeaderValidation
        $siteUrl = $response.value.siteUrl
        Write-Host "##vso[task.setvariable variable=previewSiteUrl]$siteUrl"
      displayName: 'Capture preview site URL'
      # The above script writes the URL into the variable `previewSiteUrl`
      # which we can use later (e.g., to post a comment on the PR).

# ---------------------------------------------------------
# 3️⃣  OPTIONAL: Cleanup when the PR is closed (or merged)
# This stage runs **only when the PR is completed** (merged or abandoned).
# It simply deletes the environment instance (which automatically tears
# down the underlying Azure resources because the environment was created
# with a *one‑time* deployment).
- stage: Cleanup
  displayName: 'Delete preview sandbox'
  condition: and(
    eq(variables['Build.Reason'], 'Complete') ,   # runs on "Complete" (merged/abandoned)
    ne(variables['System.PullRequest.TargetBranch'], '')
  )
  jobs:
  - job: DeletePreview
    displayName: 'Delete preview environment'
    steps:
    # Use the Azure DevOps REST API to delete the environment instance
    - powershell: |
        $org = '${{ org }}'
        $repo = '${{ repo.name }}'
        $runId = '${{ runId }}'
        $pat = '${{ secrets.AZDO_PAT }}'   # a PAT with *Delete environment* scope
        $baseUrl = "https://dev.azure.com/$org/$repo/_apis/build/runs/$runId/envurations?api-version=7.1-preview"
        $response = Invoke-RestMethod -Method Get -Uri $baseUrl -Headers @{Authorization = "Basic $([Convert]::ToSecureString ':' $pat -AsPlainText -Force)"} -SkipHeaderValidation
        foreach ($env in $response.value) {
          if ($env.name -eq 'preview') {
            $delUrl = "https://dev.azure.com/$org/$repo/_apis/build/runs/$runId/envocations/$($env.id)?api-version=7.1-preview"
            Invoke-RestMethod -Method Delete -Uri $delUrl -Headers @{Authorization = "Basic $([Convert]::ToSecureString ':' $pat -AsPlainText -Force)"} -SkipHeaderValidation
            Write-Host "Deleted preview environment $($env.id)"
          }
        }
      displayName: 'Delete preview environment via REST API'
```

#### What changed, in plain English

| Section | What it does |
|---------|--------------|
| **Variable `previewSiteUrl`** | Holds the URL of the automatically created sandbox so you can post it back to the PR, send a Teams/Slack message, or use it in later steps. |
| **Stage `Preview`** | Runs **only on pull‑request builds**. It **deploys to the `preview` environment** that we defined earlier. No script is needed – Azure DevOps triggers the Bicep deployment behind the scenes. |
| **`Cleanup` stage** | When the PR is completed (merged, closed, or abandoned) this stage deletes the environment instance, which automatically removes the Azure resources (the sandbox). |
| **No Bash / CLI** | All the heavy lifting (creating the sandbox, pulling the container image, applying app settings) is done by the **environment definition** – you don’t need to run `az group create`, `az deployment group create`, etc. |

---

## 🎯 How it looks to a developer using the PR

1. **Open a PR** (or push new commits).  
2. Azure DevOps automatically **kicks off the `Preview` stage**.  
3. The **preview environment** creates a **unique Azure resource group** (or a dedicated **App Service plan + Web App**) that:  
   * Pulls the **latest container image** from your ACR (or from the tag you passed).  
   * Applies the **app settings** you listed (e.g., `DB_CONNECTION_STRING`).  
   * Exposes a **public URL** like `https://my‑nextjs‑preview‑123.azurewebsites.net`.  
4. The pipeline **captures that URL** and stores it in the variable `previewSiteUrl`.  
5. You can **use that URL** in a downstream step – for example, post a comment on the PR, send a message to a Teams channel, or run integration tests against it.  
6. When the PR is **merged or closed**, the **Cleanup stage** deletes the environment, removing all Azure resources automatically – **no manual cleanup needed**.

---

## 📦 What you need to have ready before this works

| Item | Why it’s needed | How to set it up |
|------|----------------|------------------|
| **Azure Service Connection** (`AzureRM-Prod`) | The pipeline needs a credential that can **create resource groups, App Service plans, and Web Apps** in the target subscription. | In Azure DevOps → **Project settings → Service connections → New service connection → Azure Resource Manager** → *Scope level*: *Subscription* → *Contributor*. Name it `AzureRM-Prod`. |
| **Azure Container Registry (ACR) credentials** | The pipeline must be able to **pull the container image** from your ACR. | Either use the same Azure service connection (it can access ACR if it has `AcrPull` role) **or** create a **container registry service connection** (`Azure Container Registry`) and reference it in the pipeline if you need to log in explicitly. |
| **PAT (Personal Access Token) with `Delete environment` scope** | The `Cleanup` stage uses the REST API to delete the environment instance. The PAT must have **`Build → Delete environment`** permission. | Create a PAT in Azure DevOps (User Settings → Personal access tokens) with **`Build → Delete environment`** checked. Store it as a secret (`AZDO_PAT`) in the pipeline. |
| **Secrets for any confidential values** (e.g., DB connection string) | If you need to inject secret values into `appSettings`, store them as **pipeline secrets** and reference them in the `appSettings` block of the Bicep template. | In Azure DevOps → **Pipelines → Library → New variable group** → add secrets → link the group to the pipeline. |
| **Node version alignment** | The Bicep template sets `linuxFxVersion: 'Node|18|linux'`. Make sure your container image uses Node 18 (or change the version to match your app). | Update the Dockerfile or the image tag accordingly. |

---

## 🚀 Quick “copy‑paste” checklist to get it running

1. **Create an Azure DevOps service connection** named `AzureRM-Prod` with **Contributor** rights on the target subscription.  
2. **Create a secret** `AZDO_PAT` (PAT with *Delete environment* scope).  
3. **Add your ACR credentials** (either via the same service connection or a dedicated container registry connection).  
4. **Add the Bicep file** (`infra/preview-environment.bicep`) to your repo.  
5. **Add the `azure-devops-environments.yml`** file (or create the environment via UI using the inline definition).  
6. **Update your pipeline**:  
   * Add the **`previewSiteUrl`** variable.  
   * Insert the **`Preview`** stage (deployment to `preview` environment).  
   * (Optional) Insert the **`Cleanup`** stage.  
7. **Commit & push** – Azure DevOps will automatically start building the preview sandbox for every PR.  

---

## 🧩 How to extend this further (optional but powerful)

| Goal | How to achieve it |
|------|-------------------|
| **Run automated integration tests against the sandbox** | Add a second job after the `DeployPreview` stage that runs `npm run test:ci` (or any test runner) against `$(previewSiteUrl)/api/health`. |
| **Post the preview URL as a comment on the PR** | Use the Azure DevOps **GitHub PR comment** task (or the `azure-devops-pull-request-comment` task) and feed it the `previewSiteUrl` variable. |
| **Auto‑assign a custom domain / TLS certificate** | Extend the Bicep template with a `Microsoft.Web/sites/domains` and `Microsoft.Web/certificates` resource, then add a step that calls the Azure CLI to bind the custom domain. |
| **Deploy a separate backend (e.g., API) to the same sandbox** | Add another Bicep resource (e.g., `Microsoft.Web/serverfarms` + `Microsoft.Web/sites`) and expose additional outputs; the same environment can host multiple apps that share the same resource group. |
| **Use GitHub Actions instead of Azure Pipelines** | The same environment definition can be consumed by GitHub Actions via the **Azure CLI** or **Azure Resource Manager** tasks – the concept of *environment as code* stays identical. |

---

## 🏁 TL;DR – One‑sentence summary

> **On a Windows machine you can let Azure DevOps automatically create a fully‑context‑aware, per‑PR sandbox (App Service + container) for a Next.js‑on‑Vercel project by defining an Azure DevOps *environment* that runs a Bicep deployment; the environment is created on every PR, gives you a URL with complete context awareness (just like v0), and is torn down automatically when the PR is finished.**

Feel free to copy the snippets above, adapt the Bicep resource names to your own naming convention, and you’ll have a **tightly‑integrated, context‑rich dev experience** for your Next.js + Vercel app – essentially the same power that v0 gives, but fully under your control inside Azure DevOps. 🎉