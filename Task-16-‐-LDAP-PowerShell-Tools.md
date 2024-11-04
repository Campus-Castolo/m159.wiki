# LDAP PowerShell Tools

## Install RSAT-Tools
```powershell
Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online
```

## LDAP Queries

### DSADD
- **Purpose:** Adds a new object to active Directory
- **Example:** Add a new user.

```Powershell
dsadd user "insert DN" -samid test -pwd testp@ssw0rd
```

### DSQUERY
- **Purpose**: Query Active Directory for objects.
- **Example**: Find all users in a specific OU.
  ```Powershell
  dsquery user "OU=Users,DC=example,DC=com"
  ```

### DSMOD
- **Purpose**: Modify an existing object in Active Directory.
- **Example**: Change a user's phone number.
  ```Powershell
  dsmod user "CN=John Doe,OU=Users,DC=example,DC=com" -tel 123-456-7890
  ```

### DSGET
- **Purpose**: Display properties of an Active Directory object.
- **Example**: Get details about a user.
  ```Powershell
  dsget user "CN=John Doe,OU=Users,DC=example,DC=com" -dn -samid -email
  ```

### DSMOVE
- **Purpose**: Move an object from one location to another in Active Directory.
- **Example**: Move a user to a different OU.
  ```Powershell
  dsmove "CN=John Doe,OU=Users,DC=example,DC=com" -newparent "OU=Admins,DC=example,DC=com"
  ```

### DSRM
- **Purpose**: Remove an object from Active Directory.
- **Example**: Delete a user.
  ```Powershell
  dsrm "CN=John Doe,OU=Users,DC=example,DC=com"
  ```

<details>
<summary>PWSH-Tool for LDAP-Queries</summary>

```Powershell
# Import the Active Directory module
Import-Module ActiveDirectory

function Show-Menu {
    Clear-Host
    Write-Host "Active Directory Management Tool" -ForegroundColor Cyan
    Write-Host "1: Create User"
    Write-Host "2: Move User"
    Write-Host "3: Delete User"
    Write-Host "4: Create Group"
    Write-Host "5: Delete Group"
    Write-Host "6: Exit"
}

function Get-OU {
    Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
}

function Get-Users {
    Get-ADUser -Filter * | Select-Object Name, DistinguishedName
}

function Get-Groups {
    Get-ADGroup -Filter * | Select-Object Name, DistinguishedName
}

function Create-User {
    $userName = Read-Host "Enter the username (sAMAccountName)"
    $firstName = Read-Host "Enter the first name"
    $lastName = Read-Host "Enter the last name"
    $ou = Get-OU | Out-GridView -Title "Select OU" -PassThru

    if ($ou) {
        $userDN = "CN=$firstName $lastName," + $ou.DistinguishedName
        New-ADUser -Name "$firstName $lastName" -SamAccountName $userName -UserPrincipalName "$userName@yourdomain.com" -Path $ou.DistinguishedName -GivenName $firstName -Surname $lastName -AccountPassword (ConvertTo-SecureString "P@ssw0rd" -AsPlainText -Force) -Enabled $true
        Write-Host "User $userName created successfully."
    } else {
        Write-Host "OU selection was canceled."
    }
}

function Move-User {
    $users = Get-Users | Out-GridView -Title "Select User to Move" -PassThru
    $newOU = Get-OU | Out-GridView -Title "Select New OU" -PassThru

    if ($users -and $newOU) {
        Move-ADObject -Identity $users.DistinguishedName -TargetPath $newOU.DistinguishedName
        Write-Host "User moved to $($newOU.Name) successfully."
    } else {
        Write-Host "Selection was canceled."
    }
}

function Delete-User {
    $users = Get-Users | Out-GridView -Title "Select User to Delete" -PassThru

    if ($users) {
        Remove-ADUser -Identity $users.DistinguishedName -Confirm:$false
        Write-Host "User $($users.Name) deleted successfully."
    } else {
        Write-Host "User deletion canceled."
    }
}

function Create-Group {
    $groupName = Read-Host "Enter the group name"
    $ou = Get-OU | Out-GridView -Title "Select OU" -PassThru

    if ($ou) {
        New-ADGroup -Name $groupName -Path $ou.DistinguishedName -GroupScope Global
        Write-Host "Group $groupName created successfully."
    } else {
        Write-Host "OU selection was canceled."
    }
}

function Delete-Group {
    $groups = Get-Groups | Out-GridView -Title "Select Group to Delete" -PassThru

    if ($groups) {
        Remove-ADGroup -Identity $groups.DistinguishedName -Confirm:$false
        Write-Host "Group $($groups.Name) deleted successfully."
    } else {
        Write-Host "Group deletion canceled."
    }
}

# Main loop
do {
    Show-Menu
    $choice = Read-Host "Select an option"

    switch ($choice) {
        1 { Create-User }
        2 { Move-User }
        3 { Delete-User }
        4 { Create-Group }
        5 { Delete-Group }
        6 { Write-Host "Exiting..."; exit }
        default { Write-Host "Invalid option. Please try again." }
    }
    
    Read-Host "Press Enter to continue"
} while ($true)
```

</details>


## Create Objects with DSADD
Create the following four Active Directory Objects with the Dsadd Cmdlet:
* User
* Computer
* Kontakt
* Gruppe

## LDAP Queries

### LDAP Query - All users in OU's

### LDAP Query - All computers in OU's

## DSMOD

### DSMOD - Add User to Group
