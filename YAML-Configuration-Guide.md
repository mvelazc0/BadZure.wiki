### YAML Configuration Guide

## Overview

BadZure uses a YAML configuration file to define the setup of an Azure AD tenant, including the number of users, groups, applications, administrative units, and attack paths. This guide will help you understand the structure and options available in the YAML configuration file.

## Example Configuration

```yaml
tenant:
  tenant_id: your-tenant-guid
  domain: contoso.onmicrosoft.com
  users: 5
  applications: 2
  groups: 2
  administrative_units: 2

attack_paths:
  attack_path_1:
    enabled: true
    initial_acess: password 
    scenario: direct
    privilege_escalation: ServicePrincipalAbuse
    method: AzureADRole
    entra_role: random

  attack_path_2:
    enabled: true
    initial_acess: token
    scenario: helpdesk
    privilege_escalation: ServicePrincipalAbuse
    method: GraphAPIPermission
    app_role: random     

  attack_path_3:
    enabled: false
    initial_acess: token
    scenario: helpdesk
    privilege_escalation: ServicePrincipalAbuse
    method: GraphAPIPermission
    app_role: random  
````

### Tenant Configuration

The `tenant` section defines the Azure AD tenant details and the number of entities to create.

- `tenant_id`: The unique identifier for your Azure AD tenant.
- `domain`: The domain associated with your Azure AD tenant.
- `users`: The number of user accounts to create.
- `applications`: The number of application registrations to create.
- `groups`: The number of groups to create.
- `administrative_units`: The number of administrative units to create.

### Attack Paths Configuration

The `attack_paths` section defines different attack paths to simulate within the tenant. Each attack path can have its own configuration.

#### Common Attack Path Options

- `enabled`: A boolean indicating whether the attack path is enabled.
- `initial_acess`: The method of initial access, either `password` or `token`.
- `scenario`: The scenario type, such as `direct` or `helpdesk`.
- `privilege_escalation`: The method of privilege escalation, such as `ServicePrincipalAbuse`.
- `method`: The method used, such as `AzureADRole` or `GraphAPIPermission`.

#### Specific Attack Path Options

- `entra_role`: Specifies the Entra role for the attack path. Set to `random` to assign a random role.
- `app_role`: Specifies the application role for the attack path. Set to `random` to assign a random app role.