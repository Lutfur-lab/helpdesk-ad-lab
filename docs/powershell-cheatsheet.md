# PowerShell cheat sheet for Active Directory

## Used in this lab
```powershell
# Which OU is a user in?
Get-ADUser safwan.ali | Select DistinguishedName

# Which groups is a user in?
Get-ADPrincipalGroupMembership john.smith | Select Name

# Who is locked out right now?
Search-ADAccount -LockedOut | Select Name, SamAccountName
```

## Useful on a service desk
```powershell
# Unlock an account
Unlock-ADAccount -Identity sara.khan

# Reset a password and force a change at next sign-in
Set-ADAccountPassword -Identity sara.khan -Reset -NewPassword (Read-Host -AsSecureString "New password")
Set-ADUser -Identity sara.khan -ChangePasswordAtLogon $true

# Disable or enable an account
Disable-ADAccount -Identity sara.khan
Enable-ADAccount -Identity sara.khan

# Add a user to a group
Add-ADGroupMember -Identity IT-Support -Members john.smith
```

## Policy and sign-in checks
```
gpupdate /force      refresh Group Policy
gpresult /r          see which policies applied
whoami /groups       groups in the current sign-in
ipconfig /all        IP and DNS settings
nslookup lab.local   test DNS
```

Tip: type the start of a cmdlet and press **Tab** to complete it.
