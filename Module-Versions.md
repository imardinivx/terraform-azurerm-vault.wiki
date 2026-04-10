# Module Versions

This page explains how to pin the module to a specific version.

## Using a Specific Version (Recommended)

Always pin to a specific version in production:

```hcl
module "vault" {
  source = "github.com/imardinivx/terraform-azurerm-vault?ref=v1.0.0"

  name                = "my-keyvault"
  resource_group_name = "my-rg"
  location            = "eastus"
  tenant_id           = data.azurerm_client_config.current.tenant_id
}
```

## Using Latest (Not Recommended for Production)

```hcl
module "vault" {
  source = "github.com/imardinivx/terraform-azurerm-vault"
  # ...
}
```

## Available Versions

| Version | Release Date | Notes |
|---------|--------------|-------|
| `v1.0.0` | 2026-04-10 | [Release notes](https://github.com/imardinivx/terraform-azurerm-vault/releases/tag/v1.0.0) |
| `v0.3.1` | 2026-04-10 | [Release notes](https://github.com/imardinivx/terraform-azurerm-vault/releases/tag/v0.3.1) |
| `v0.3.0` | 2026-04-10 | [Release notes](https://github.com/imardinivx/terraform-azurerm-vault/releases/tag/v0.3.0) |
| `v0.2.0` | 2026-04-10 | [Release notes](https://github.com/imardinivx/terraform-azurerm-vault/releases/tag/v0.2.0) |
| `v0.1.0` | 2026-04-10 | [Release notes](https://github.com/imardinivx/terraform-azurerm-vault/releases/tag/v0.1.0) |
