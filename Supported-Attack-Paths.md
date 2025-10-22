# Supported Attack Paths

## Overview

BadZure supports multiple attack path scenarios that simulate real-world privilege escalation techniques in Azure and Azure AD environments. Each attack path represents a complete attack chain from initial access to privilege escalation, designed to test security controls and detection capabilities.

## Supported Attack Paths

### 1. ServicePrincipalAbuse

**Description**: This attack path simulates scenarios where an attacker exploits misconfigured service principal permissions to escalate privileges within an Azure AD tenant. The attack leverages the common misconfiguration where users are granted ownership of application registrations that have excessive permissions.

**Attack Scenario**: 
- An attacker gains initial access to a user account through credential compromise or social engineering
- The compromised user account has been granted ownership of an application registration
- The application has been assigned high-privileged Azure AD roles or Graph API permissions
- The attacker generates new client credentials for the application and uses them to access resources with elevated privileges

**Technical Implementation**:
- Creates a user account with password or token-based authentication
- Assigns the user as owner of a randomly selected application registration
- Grants the application either Azure AD directory roles or Graph API application permissions
- Supports both direct access scenarios and helpdesk administrator privilege escalation paths

**Configuration Options**:
```yaml
privilege_escalation: ServicePrincipalAbuse
method: AzureADRole | GraphAPIPermission
scenario: direct | helpdesk
initial_access: password | token
entra_role: <role_id> | random | [<role_id1>, <role_id2>]
app_role: <permission_id> | random | [<permission_id1>, <permission_id2>]
```

**Real-World Relevance**: This attack path is based on common misconfigurations where developers or administrators are granted application ownership without proper governance, leading to potential privilege escalation vectors.

---

### 2. KeyVaultAbuse

**Description**: This attack path simulates scenarios where an attacker gains unauthorized access to Azure Key Vault to retrieve application secrets, which are then used for privilege escalation. The attack exploits overprivileged access to Key Vault resources and the common practice of storing application credentials in Key Vault.

**Attack Scenario**:
- An attacker gains initial access through compromised credentials or insider threat
- The attacker's identity (user, service principal, or managed identity) has been granted excessive permissions to an Azure Key Vault
- Application client secrets are stored in the Key Vault for legitimate operational purposes
- The attacker retrieves the client secrets from Key Vault and uses them to authenticate as the application
- The application has high-privileged permissions that allow further privilege escalation

**Technical Implementation**:
- Creates Azure Key Vault with RBAC authorization enabled
- Assigns Key Vault Contributor role to the specified principal type (user, service principal, or managed identity)
- Generates and stores application client secrets in the Key Vault
- Configures the target application with high-privileged Azure AD roles or Graph API permissions
- Supports flexible principal types including VM managed identities for cloud-native attack scenarios

**Principal Types**:
- **User**: Regular user account gains Key Vault access through role assignment
- **Service Principal**: Application service principal is granted Key Vault permissions
- **Managed Identity**: Virtual machine managed identity is assigned Key Vault access

**Configuration Options**:
```yaml
privilege_escalation: KeyVaultAbuse
principal_type: user | service_principal | managed_identity
method: AzureADRole | GraphAPIPermission
scenario: direct | helpdesk
initial_access: password | token
entra_role: <role_id> | random | [<role_id1>, <role_id2>]
app_role: <permission_id> | random | [<permission_id1>, <permission_id2>]
```

**Real-World Relevance**: This attack path reflects common scenarios where Key Vault access controls are misconfigured, allowing unauthorized access to sensitive application credentials. It's particularly relevant in cloud-native environments where managed identities are used extensively.

---

### 3. StorageAccountAbuse

**Description**: This attack path simulates scenarios where an attacker gains access to Azure Storage Account to retrieve certificates and private keys used for application authentication. The attack exploits misconfigured storage permissions and the practice of storing authentication materials in blob storage.

**Attack Scenario**:
- An attacker gains initial access to an identity with storage account permissions
- The attacker's identity has been granted read access to Azure Blob Storage containers
- Application certificates and private keys are stored in the storage account for operational purposes
- The attacker downloads the certificate and private key files from storage
- The attacker uses certificate-based authentication to impersonate the application
- The application has high-privileged permissions that enable further privilege escalation

**Technical Implementation**:
- Creates Azure Storage Account with private blob containers
- Generates self-signed X.509 certificates and private keys for target applications
- Uploads certificate (.pem) and private key (.key) files to storage containers
- Registers certificates with target applications for authentication
- Assigns Storage Blob Data Reader role to the specified principal type
- Configures applications with high-privileged Azure AD roles or Graph API permissions

**Certificate Management**:
- Automatically generates self-signed certificates with 1-year validity
- Creates unique certificate and key file names to prevent conflicts
- Stores certificates in dedicated storage containers with private access
- Registers certificates with applications using Terraform automation

**Principal Types**:
- **User**: Regular user account gains storage access through role assignment
- **Service Principal**: Application service principal is granted storage permissions  
- **Managed Identity**: Virtual machine managed identity is assigned storage access

**Configuration Options**:
```yaml
privilege_escalation: StorageAccountAbuse
principal_type: user | service_principal | managed_identity
method: AzureADRole | GraphAPIPermission
initial_access: password | token
entra_role: <role_id> | random | [<role_id1>, <role_id2>]
app_role: <permission_id> | random | [<permission_id1>, <permission_id2>]
```

**Real-World Relevance**: This attack path is based on real scenarios where organizations store authentication certificates in cloud storage without proper access controls. It's particularly relevant for testing certificate-based authentication security and storage access controls.

---

## Attack Path Components

### Initial Access Methods

**Password-based Access**:
- Simulates credential compromise scenarios
- Provides direct username/password authentication
- Suitable for testing password-based attack vectors

**Token-based Access**:
- Simulates token theft or session hijacking scenarios  
- Generates JWT access tokens for authentication
- Suitable for testing token-based attack vectors

### Scenarios

**Direct Scenario**:
- Attacker gains direct access to the target user account
- No intermediate privilege escalation required
- Simulates straightforward credential compromise

**Helpdesk Scenario**:
- Attacker first compromises a helpdesk administrator account
- Uses helpdesk privileges to reset target user passwords
- Simulates insider threat or helpdesk account compromise

### Privilege Escalation Methods

**AzureADRole Method**:
- Assigns Azure AD directory roles to applications
- Enables tenant-wide administrative privileges
- Suitable for testing role-based privilege escalation

**GraphAPIPermission Method**:
- Assigns Microsoft Graph API application permissions
- Enables programmatic access to tenant resources
- Suitable for testing API-based privilege escalation

Organizations can use these attack paths to validate their security controls, detection capabilities, and incident response procedures in a controlled environment.