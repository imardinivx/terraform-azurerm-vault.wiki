# Usage Examples

## Basic Usage

```hcl
data "azurerm_client_config" "current" {}

module "vault" {
  source = "github.com/imardinivx/terraform-azurerm-vault?ref=v1.1.0"

  location = "<location>"
  name = "<name>"
  resource_group_name = "<resource_group_name>"
  tenant_id = "<tenant_id>"

  tags = {
    Environment = "production"
  }
}
```

## With Network Restrictions

```hcl
module "vault" {
  source = "github.com/imardinivx/terraform-azurerm-vault?ref=v1.1.0"

  location = "<location>"
  name = "<name>"
  resource_group_name = "<resource_group_name>"
  tenant_id = "<tenant_id>"
  public_network_access_enabled = false

  network_acls = {
    default_action             = "Deny"
    bypass                     = "AzureServices"
    ip_rules                   = ["203.0.113.0/24"]
    virtual_network_subnet_ids = [azurerm_subnet.main.id]
  }
}
```

## With Premium SKU

```hcl
module "vault" {
  source = "github.com/imardinivx/terraform-azurerm-vault?ref=v1.1.0"

  location = "<location>"
  name = "<name>"
  resource_group_name = "<resource_group_name>"
  tenant_id = "<tenant_id>"
  sku_name = "premium"

  purge_protection_enabled   = true
  soft_delete_retention_days = 90
}
```
