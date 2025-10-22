### YAML Configuration Guide

## Overview

BadZure uses a YAML configuration file to define the setup of an Azure AD tenant, including the number of users, groups, applications, administrative units, Azure resources, and attack paths. This guide will help you understand the structure and options available in the YAML configuration file.

## Example Configuration

```yaml
tenant:
  tenant_id: your-tenant-guid
  domain: contoso.onmicrosoft.com
  subscription_id: your-subscription-guid
  
  # Azure AD Entities
  users: 100
  applications: 30
  groups: 20
  administrative_units: 30
  
  # Azure Resources
  resource_groups: 10
  key_vaults: 10
  storage_accounts: 10
  virtual_machines: 10

attack_paths:
  attack_path_1:
    enabled: true
    initial_access: password 
    scenario: direct
    privilege_escalation: ServicePrincipalAbuse
    method: AzureADRole
    entra_role: random

  attack_path_2:
    enabled: true
    initial_access: token
    scenario: helpdesk
    privilege_escalation: KeyVaultAbuse
    principal_type: managed_identity
    method: GraphAPIPermission
    app_role: random

  attack_path_3:
    enabled: true
    initial_access: password
    privilege_escalation: StorageAccountAbuse
    principal_type: user
    method: AzureADRole
    entra_role: 
      - e8611ab8-c189-46e8-94e1-60213ab1f814  # Privileged Role Administrator
      - 7be44c8a-adaf-4e2a-84d6-ab2649e08a13  # Privileged Authentication Administrator
```

## Tenant Configuration

The `tenant` section defines the Azure AD tenant details and the number of entities to create.

### Basic Tenant Settings
- `tenant_id`: The unique identifier for your Azure AD tenant.
- `domain`: The domain associated with your Azure AD tenant (e.g., contoso.onmicrosoft.com).
- `subscription_id`: The Azure subscription ID for provisioning Azure resources.

### Azure AD Entities
- `users`: The number of user accounts to create (recommended: 50-200 for realistic scenarios).
- `applications`: The number of application registrations to create (recommended: 20-50).
- `groups`: The number of security groups to create.
- `administrative_units`: The number of administrative units to create.

### Azure Resources (New in Dev Branch)
- `resource_groups`: The number of Azure resource groups to create.
- `key_vaults`: The number of Azure Key Vaults to provision.
- `storage_accounts`: The number of Azure Storage Accounts to create.
- `virtual_machines`: The number of virtual machines to deploy (Linux VMs with networking).

## Attack Paths Configuration

The `attack_paths` section defines different attack paths to simulate within the tenant. Each attack path can have its own configuration and represents a complete attack scenario from initial access to privilege escalation.

### Common Attack Path Options

- **enabled**: A boolean indicating whether the attack path is enabled.
  - **true**: The attack path is enabled and will be configured.
  - **false**: The attack path is disabled and will not be configured.

- **initial_access**: The method of initial access, either `password` or `token`.
  - **password**: Assigns a password to the user for initial access, simulating scenarios where an attacker has obtained valid credentials.
  - **token**: Generates JWT access tokens for initial access, simulating scenarios where an attacker uses stolen tokens.

- **scenario**: The scenario type, such as `direct` or `helpdesk`.
  - **direct**: Simulates direct access scenarios where the attacker gains initial access through user accounts with assigned passwords or tokens.
  - **helpdesk**: Simulates scenarios where the attacker gains initial access through helpdesk accounts with specific roles (Helpdesk Administrator role).

- **privilege_escalation**: The method of privilege escalation. Available options:
  - **ServicePrincipalAbuse**: Simulates privilege escalation by abusing misconfigurations in service principal roles and permissions.
  - **KeyVaultAbuse**: Simulates privilege escalation through Azure Key Vault access to retrieve application secrets.
  - **StorageAccountAbuse**: Simulates privilege escalation through Azure Storage Account access to retrieve certificates and private keys.

- **method**: The method used for privilege escalation:
  - **AzureADRole**: Assigns Azure AD roles to users or applications to simulate privilege escalation through role abuse.
  - **GraphAPIPermission**: Assigns Graph API permissions to applications to simulate privilege escalation through permission abuse.

### Principal Types (New Feature)

For **KeyVaultAbuse** and **StorageAccountAbuse** attack paths, you can specify the type of principal that will have access to the Azure resources:

- **principal_type**: The type of identity that will be granted access:
  - **user**: A regular user account will be granted access to the resource.
  - **service_principal**: An application's service principal will be granted access.
  - **managed_identity**: A virtual machine's managed identity will be granted access.

### Role and Permission Configuration

#### Single Role/Permission Assignment
```yaml
entra_role: e8611ab8-c189-46e8-94e1-60213ab1f814  # Privileged Role Administrator
app_role: 06b708a9-e830-4db3-a914-8e69da51d44f   # AppRoleAssignment.ReadWrite.All
```

#### Multiple Role/Permission Assignment
```yaml
entra_role: 
  - e8611ab8-c189-46e8-94e1-60213ab1f814  # Privileged Role Administrator
  - 7be44c8a-adaf-4e2a-84d6-ab2649e08a13  # Privileged Authentication Administrator

app_role:
  - 06b708a9-e830-4db3-a914-8e69da51d44f  # AppRoleAssignment.ReadWrite.All
  - 9e3f62cf-ca93-4989-b6ce-bf83c28f9fe8  # RoleManagement.ReadWrite.Directory
```

#### Random Assignment
```yaml
entra_role: random  # Assigns a random high-privileged Entra role
app_role: random    # Assigns a random high-privileged Graph API permission
```