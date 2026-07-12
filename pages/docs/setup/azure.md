---
icon: lucide/hammer
title: Azure CLI Setup
tags:
  - Cloud
  - Setup
  - Azure
---

# Azure CLI setup



To begin working with Azure, you will first need to install the Microsoft Azure
CLI from the Met Office Company Portal application.

We use the Bicep declarative language to create and manage our Azure
infrastructure as code. Bicep is included in the Azure CLI, and you should
ensure that you are using the latest version:

``` pwsh title="Azure CLI"
az bicep upgrade # (1)!
```

1.  You do not require elevated Windows privileges when upgrading Bicep. Azure
    CLI extensions like Bicep are installed as Python wheels in your `AppData`
    folder.

## Authorising access

The following Entra PIM groups are currently available:

- `az-sub-datatransfersolution-dev-role-Engineer`

You will need to activate the relevant group in the
[Azure portal](https://portal.azure.com){target="_blank"} before you can access
the Azure subscription.

## Logging in

After activating your PIM group, you can login:

``` pwsh title="Azure CLI"
az login
```

Select the `sub-datatransfersolution-dev-uksouth-01` subscription at login.

## Links

