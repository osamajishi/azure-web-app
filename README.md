# Creating an Azure App Service Web App

Hands-on Azure laboratory demonstrating Azure App Service fundamentals: creating a Linux Web App with a .NET 10 runtime stack on a Basic B1 App Service plan, reviewing the running web app and its default domain in the Azure portal, validating the provisioned resources in the resource group, and confirming the web app is live through its default Azure App Service page.

---

## 1. Architecture & Provisioned Resources

### Core Infrastructure Topology

| Resource Type | Resource Name | Specification / Tier | Region / Location |
| :--- | :--- | :--- | :--- |
| **App Service Plan** | `ASP-lab3032297488e48b10aa-bdd2` | Linux, Basic B1, capacity 1 | East US |
| **Web App (App Service)** | `labapposa` | Linux, .NET 10 runtime stack, Code publishing model, status Running | East US |
| **Resource Group** | Lab resource group (name not shown in the screenshots) | 1 succeeded deployment, containing the App Service plan and the Web App | East US |

### Web App Configuration

| Setting | Value |
| :--- | :--- |
| Default domain | `labapposa-agdnbxcrgng8hza5.eastus-01.azurewebsites.net` |
| Operating system | Linux |
| Runtime stack | .NET 10 (`DOTNETCORE\|10.0`) |
| Publishing model | Code |
| App Service plan | `ASP-lab3032297488e48b10aa-bdd2` (B1: 1) |
| HTTPS only | Enabled |
| Minimum TLS version | 1.2 |
| FTPS state | FTPS only |
| Basic publishing credentials (FTP and SCM) | Not allowed |
| Always On | Disabled |
| Number of workers | 1 |
| Client affinity | Disabled |
| Public network access | Enabled |
| Private endpoint connections | 0 |
| Virtual network integration | Not configured |
| Application Insights | Not enabled |
| Deployment provider | None (no application code deployed yet) |
| Custom domain | None added |

The exported Azure Resource Manager template for the resource group is included in this repository as [`template.json`](template.json). It contains the Linux App Service plan, the Web App, its site configuration, the FTP and SCM basic publishing credential policies, and the default hostname binding.

---

## 2. Step-by-Step Implementation

### Step 1: Review the Created Web App

Opened the `labapposa` Web App in the Azure portal and reviewed the Overview essentials. The web app showed status Running in East US, on the `ASP-lab3032297488e48b10aa-bdd2` App Service plan (B1: 1) with a Linux operating system and the default domain `labapposa-agdnbxcrgng8hza5.eastus-01.azurewebsites.net`. The Properties tab confirmed the Code publishing model and the .NET 10 runtime stack. The portal could not fetch health check data at that moment, Application Insights was not enabled, and the Deployment Center showed no deployment provider, confirming no application code had been published yet.

![Web App Overview](images/01-web-app-overview.png)

*The `labapposa` Web App overview showing Running status, East US location, Linux operating system, .NET 10 runtime stack and the B1 App Service plan.*

---

### Step 2: Review the Resource Group

Reviewed the lab resource group in the Azure portal. It was located in East US with 1 succeeded deployment and contained exactly two resources: the `ASP-lab3032297488e48b10aa-bdd2` App Service plan and the `labapposa` App Service, both in East US.

![Resource Group Resources](images/02-resource-group-resources.png)

*The resource group containing the App Service plan and the Web App in East US with 1 succeeded deployment.*

---

### Step 3: Validate the Web App in the Browser

Browsed to the web app default domain over HTTPS. The default Azure App Service page loaded with the message "Your web app is running and waiting for your content" and a Built with .NET badge, confirming the web app was live and ready to receive application content through the Deployment Center or a Quickstart.

![Web App Running Default Page](images/03-web-app-running-default-page.png)

*The default Azure App Service page at the web app default domain confirming the web app is running and waiting for content.*

---

## 3. Validation Summary

- The `labapposa` Web App showed status Running in East US on a Linux Basic B1 App Service plan.
- The portal confirmed the .NET 10 runtime stack, Code publishing model and the default `azurewebsites.net` domain.
- The resource group showed 1 succeeded deployment containing only the App Service plan and the Web App, both in East US.
- Browsing to the default domain over HTTPS loaded the default Azure App Service page, confirming the web app was live.
- HTTPS only is enabled with minimum TLS 1.2, FTPS-only access, and basic publishing credentials disabled for FTP and SCM, as recorded in the exported template.
- No custom application code is claimed as deployed, because the Deployment Center showed no deployment provider and the browser showed the default waiting-for-content page.

---

## 4. Skills Demonstrated

- Azure App Service Web App creation and review in the Azure portal
- App Service plan selection (Linux, Basic B1) and region selection
- Runtime stack selection (.NET 10 on Linux) and Code publishing model
- Default domain identification and HTTPS validation in the browser
- Web app security settings review (HTTPS only, TLS 1.2, FTPS only, basic publishing credentials)
- Networking review (public network access, private endpoints, virtual network integration)
- Resource group validation of provisioned App Service resources
- Azure Resource Manager template export
