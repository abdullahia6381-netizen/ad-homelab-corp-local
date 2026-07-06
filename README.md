# Active Directory Domain Controller Lab — corp.local

A hands-on Windows Server 2022 Active Directory environment built on AWS EC2 and configured entirely through PowerShell — domain creation, OU/user structure, Group Policy, and a domain-wide password policy.

**Platform:** AWS EC2 (t3.micro) | **OS:** Windows Server 2022 | **Domain:** corp.local | **NetBIOS:** CORP

---

## Step 1 — Install Active Directory Domain Services

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```
Result: Success, no restart required.

## Step 2 — Promote to Domain Controller

```powershell
Install-ADDSForest `
  -DomainName "corp.local" `
  -DomainNetbiosName "CORP" `
  -InstallDns:$true `
  -Force:$true
```
Server restarted automatically after promotion.

## Step 3 — Create Organizational Units & Users

```powershell
New-ADOrganizationalUnit -Name "Corp Users" -Path "DC=corp,DC=local"
New-ADOrganizationalUnit -Name "Corp Computers" -Path "DC=corp,DC=local"

New-ADUser -Name "John Doe" -SamAccountName "jdoe" `
  -UserPrincipalName "jdoe@corp.local" -Path "OU=Corp Users,DC=corp,DC=local" `
  -AccountPassword (ConvertTo-SecureString "<REDACTED>" -AsPlainText -Force) -Enabled $true

New-ADUser -Name "Jane Smith" -SamAccountName "jsmith" `
  -UserPrincipalName "jsmith@corp.local" -Path "OU=Corp Users,DC=corp,DC=local" `
  -AccountPassword (ConvertTo-SecureString "<REDACTED>" -AsPlainText -Force) -Enabled $true
```

![Creating OUs and users in PowerShell](screenshots/create-ous-users.png)
![Verifying users were created successfully](screenshots/verify-users.png)

## Step 4 — Configure Group Policy

```powershell
New-GPO -Name "Corp User Policy" | New-GPLink -Target "OU=Corp Users,DC=corp,DC=local"

# Applied a wallpaper policy via registry key
Set-GPRegistryValue -Name "Corp User Policy" ...
```

![GPO created and linked to Corp Users OU](screenshots/gpo-created.png)
![GPO inheritance verified on Corp Users OU](screenshots/gpo-inheritance.png)

## Step 5 — Set Domain Password Policy

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "corp.local" `
  -MinPasswordLength 10 `
  -PasswordHistoryCount 10 `
  -MaxPasswordAge "90.00:00:00" `
  -LockoutThreshold 5 `
  -LockoutDuration "00:30:00" `
  -ComplexityEnabled $true
```

![Setting the domain password policy](screenshots/password-policy.png)
![Password policy verified successfully](screenshots/password-policy-verified.png)

---

## What Was Built

| Component | Detail |
|---|---|
| Domain | corp.local |
| Domain Controller | EC2AMAZ-TEBVCUT.corp.local |
| DNS | Integrated with AD DS |
| Organizational Units | Corp Users, Corp Computers |
| Users | jdoe (John Doe), jsmith (Jane Smith) |
| Group Policy | Corp User Policy — linked to Corp Users OU |
| Password Policy | 10-char min, complexity on, 5-attempt lockout |

## What I Learned

- End-to-end domain controller promotion and forest creation using `Install-ADDSForest`, including how DNS integrates automatically with AD DS.
- Structuring an OU hierarchy before adding objects, so GPOs can target specific segments of the domain rather than the whole forest.
- Linking and verifying Group Policy inheritance with `Get-GPInheritance` — confirming a GPO is actually applied where intended, not just created.
- Configuring and validating a domain-wide password policy against real security baselines (minimum length, history, lockout threshold/duration).

## Notes

- Public IP address, instance ID, and account passwords have been redacted from this documentation for security. The lab environment has since been decommissioned.
