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
<summary>DS tool - dynamic</summary>

```powershell
# Import Active Directory module
Import-Module ActiveDirectory

Write-Output "Active Directory Management Tool"
Write-Host "1: Create User"
Write-Host "2: Modify User"
Write-Host "3: Move User"
Write-Host "4: Delete User"
Write-Host "5: Create Computer"
Write-Host "6: Modify Computer"
Write-Host "7: Move Computer"
Write-Host "8: Delete Computer"
Write-Host "9: Create Contact"
Write-Host "10: Delete Contact"
Write-Host "11: Create Group"
Write-Host "12: Delete Group"
Write-Host "13: Get User Info"
Write-Host "14: Exit"
$choice = Read-Host "Select an option by number"

# Function to select an Organizational Unit with Out-GridView
function Select-OU {
    $ouList = Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
    $selectedOU = $ouList | Out-GridView -Title "Select Organizational Unit (OU)" -PassThru
    return $selectedOU.DistinguishedName
}

# Function to select User
function Select-User {
    $userList = dsquery user -limit 0 | ForEach-Object { $_ -replace '^CN=', '' }
    $selectedUser = $userList | Out-GridView -Title "Select User" -PassThru
    return $selectedUser
}

# Function to select Computer
function Select-Computer {
    $computerList = dsquery computer -limit 0 | ForEach-Object { $_ -replace '^CN=', '' }
    $selectedComputer = $computerList | Out-GridView -Title "Select Computer" -PassThru
    return $selectedComputer
}

# Function to select Group
function Select-Group {
    $groupList = dsquery group -limit 0 | ForEach-Object { $_ -replace '^CN=', '' }
    $selectedGroup = $groupList | Out-GridView -Title "Select Group" -PassThru
    return $selectedGroup
}

# Switch to handle each option
switch ($choice) {
    '1' {
        # Create User
        $username = Read-Host "Enter Username (sAMAccountName)"
        $password = Read-Host "Enter Password" -AsSecureString
        $fullname = Read-Host "Enter Full Name (CN)"
        $ou = Select-OU
        if ($ou) {
            $plainPassword = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($password))
            dsadd user "cn=$fullname,$ou" -samid $username -pwd $plainPassword -display "$fullname" -disabled no
            Write-Output "User $username created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '2' {
        # Modify User
        $user = Select-User
        if ($user) {
            $newDescription = Read-Host "Enter new description"
            dsmod user $user -desc $newDescription
            Write-Output "User modified successfully."
        } else {
            Write-Host "User selection was canceled."
        }
    }
    '3' {
        # Move User
        $user = Select-User
        $newOU = Select-OU
        if ($user -and $newOU) {
            dsmove $user -newparent $newOU
            Write-Output "User moved to new OU successfully."
        } else {
            Write-Host "Operation canceled."
        }
    }
    '4' {
        # Delete User
        $user = Select-User
        if ($user) {
            dsrm $user -noprompt
            Write-Output "User deleted successfully."
        } else {
            Write-Host "User deletion canceled."
        }
    }
    '5' {
        # Create Computer
        $computername = Read-Host "Enter Computer Name (CN)"
        $ou = Select-OU
        if ($ou) {
            dsadd computer "cn=$computername,$ou" -disabled no
            Write-Output "Computer $computername created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '6' {
        # Modify Computer
        $computer = Select-Computer
        if ($computer) {
            $newDescription = Read-Host "Enter new description for the computer"
            dsmod computer $computer -desc $newDescription
            Write-Output "Computer modified successfully."
        } else {
            Write-Host "Computer selection was canceled."
        }
    }
    '7' {
        # Move Computer
        $computer = Select-Computer
        $newOU = Select-OU
        if ($computer -and $newOU) {
            dsmove $computer -newparent $newOU
            Write-Output "Computer moved to new OU successfully."
        } else {
            Write-Host "Operation canceled."
        }
    }
    '8' {
        # Delete Computer
        $computer = Select-Computer
        if ($computer) {
            dsrm $computer -noprompt
            Write-Output "Computer deleted successfully."
        } else {
            Write-Host "Computer deletion canceled."
        }
    }
    '9' {
        # Create Contact
        $contactname = Read-Host "Enter Contact Name (CN)"
        $email = Read-Host "Enter Email Address"
        $telephone = Read-Host "Enter Telephone Number"
        $title = Read-Host "Enter Job Title"
        $company = Read-Host "Enter Company"
        $ou = Select-OU
        if ($ou) {
            dsadd contact "cn=$contactname,$ou" -email $email -tel $telephone -title $title -company $company
            Write-Output "Contact $contactname created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '10' {
        # Delete Contact
        $contact = dsquery contact -limit 1 | Out-GridView -Title "Select Contact to Delete" -PassThru
        if ($contact) {
            dsrm $contact -noprompt
            Write-Output "Contact deleted successfully."
        } else {
            Write-Host "Contact deletion canceled."
        }
    }
    '11' {
        # Create Group
        $groupname = Read-Host "Enter Group Name (CN)"
        $scope = Read-Host "Enter Group Scope (l - local, g - global, u - universal)"
        $ou = Select-OU
        if ($ou) {
            dsadd group "cn=$groupname,$ou" -scope $scope
            Write-Output "Group $groupname created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '12' {
        # Delete Group
        $group = Select-Group
        if ($group) {
            dsrm $group -noprompt
            Write-Output "Group deleted successfully."
        } else {
            Write-Host "Group deletion canceled."
        }
    }
    '13' {
        # Get User Info
        $user = Select-User
        if ($user) {
            dsget user $user
        } else {
            Write-Host "User information retrieval canceled."
        }
    }
    '14' {
        # Exit
        Write-Host "Exiting..."
        exit
    }
    default {
        Write-Host "Invalid option. Please try again."
    }
}

Write-Output "Active Directory Management Operation Completed."

```

</details>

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

<details>
<summary>DSADDS TOOL - DYNAMIC</summary

```Powershell
# Import Active Directory module
Import-Module ActiveDirectory

Write-Output "Active Directory Object Creator"
Write-Output "Select the type of object to create:"
Write-Output "1 - User"
Write-Output "2 - Computer"
Write-Output "3 - Contact"
Write-Output "4 - Group"
$objectType = Read-Host "Enter the number corresponding to the object type"

# Function to select an Organizational Unit with Out-GridView
function Select-OU {
    $ouList = Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
    $selectedOU = $ouList | Out-GridView -Title "Select Organizational Unit (OU)" -PassThru
    return $selectedOU.DistinguishedName
}

switch ($objectType) {
    '1' {
        # User
        $username = Read-Host "Enter Username (sAMAccountName)"
        $password = Read-Host "Enter Password" -AsSecureString
        $fullname = Read-Host "Enter Full Name (CN)"
        $ou = Select-OU
        if ($ou) {
            Write-Output "Creating User $username..."
            $plainPassword = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR($password))
            dsadd user "cn=$fullname,$ou" -samid $username -pwd $plainPassword -display "$fullname" -disabled no
            Write-Output "User $username created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '2' {
        # Computer
        $computername = Read-Host "Enter Computer Name (CN)"
        $ou = Select-OU
        if ($ou) {
            Write-Output "Creating Computer $computername..."
            dsadd computer "cn=$computername,$ou" -disabled no
            Write-Output "Computer $computername created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '3' {
        # Contact
        $contactname = Read-Host "Enter Contact Name (CN)"
        $email = Read-Host "Enter Email Address"
        $telephone = Read-Host "Enter Telephone Number"
        $title = Read-Host "Enter Job Title"
        $company = Read-Host "Enter Company"
        $ou = Select-OU
        if ($ou) {
            Write-Output "Creating Contact $contactname..."
            dsadd contact "cn=$contactname,$ou" -email $email -tel $telephone -title $title -company $company
            Write-Output "Contact $contactname created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    '4' {
        # Group
        $groupname = Read-Host "Enter Group Name (CN)"
        $scope = Read-Host "Enter Group Scope (l - local, g - global, u - universal)"
        $ou = Select-OU
        if ($ou) {
            Write-Output "Creating Group $groupname..."
            dsadd group "cn=$groupname,$ou" -scope $scope
            Write-Output "Group $groupname created successfully in $ou."
        } else {
            Write-Host "OU selection was canceled."
        }
    }
    default {
        Write-Output "Invalid selection. Please run the script again and select a valid option."
    }
}

Write-Output "Active Directory Object Creation Completed."
```

</details>

<details>
<summary>PWSH-Tool AD</summary>

```Powershell
# Import the Active Directory module
Import-Module ActiveDirectory

function Show-Menu {
    Clear-Host
    Write-Host "Active Directory Management Tool" -ForegroundColor Cyan
    Write-Host "1: Create User"
    Write-Host "2: Move User"
    Write-Host "3: Delete User"
    Write-Host "4: Create Computer"
    Write-Host "5: Move Computer"
    Write-Host "6: Delete Computer"
    Write-Host "7: Create Contact"
    Write-Host "8: Delete Contact"
    Write-Host "9: Create Group"
    Write-Host "10: Delete Group"
    Write-Host "11: Exit"
}

function Get-OU {
    Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
}

function Get-Users {
    Get-ADUser -Filter * | Select-Object Name, DistinguishedName
}

function Get-Computers {
    Get-ADComputer -Filter * | Select-Object Name, DistinguishedName
}

function Get-Contacts {
    Get-ADObject -Filter { ObjectClass -eq "contact" } | Select-Object Name, DistinguishedName
}

function Get-Groups {
    Get-ADGroup -Filter * | Select-Object Name, DistinguishedName
}

function Create-User {
    $userName = Read-Host "Enter the username (sAMAccountName)"
    $firstName = Read-Host "Enter the first name"
    $lastName = Read-Host "Enter the last name"
    $ou = Get-OU | Out-GridView -Title "Select OU" -PassThru
    
    $password = Read-Host "Enter the password" -AsSecureString
    
    if ($ou) {
        try {
            New-ADUser -Name "$firstName $lastName" `
                       -SamAccountName $userName `
                       -UserPrincipalName "$userName@yourdomain.com" `
                       -Path $ou.DistinguishedName `
                       -GivenName $firstName `
                       -Surname $lastName `
                       -AccountPassword $password `
                       -Enabled $true
            
            Write-Host "User $userName created successfully in $($ou.Name)."
        } catch {
            Write-Host "Error creating user: $_"
        }
    } else {
        Write-Host "OU selection was canceled."
    }
}

function Move-User {
    $users = Get-Users | Out-GridView -Title "Select User to Move" -PassThru
    $newOU = Get-OU | Out-GridView -Title "Select New OU" -PassThru

    if ($users -and $newOU) {
        try {
            Move-ADObject -Identity $users.DistinguishedName -TargetPath $newOU.DistinguishedName
            Write-Host "User moved to $($newOU.Name) successfully."
        } catch {
            Write-Host "Error moving user: $_"
        }
    } else {
        Write-Host "Selection was canceled."
    }
}

function Delete-User {
    $users = Get-Users | Out-GridView -Title "Select User to Delete" -PassThru

    if ($users) {
        try {
            Remove-ADUser -Identity $users.DistinguishedName -Confirm:$false
            Write-Host "User $($users.Name) deleted successfully."
        } catch {
            Write-Host "Error deleting user: $_"
        }
    } else {
        Write-Host "User deletion canceled."
    }
}

function Create-Computer {
    $computerName = Read-Host "Enter the computer name"
    $ou = Get-OU | Out-GridView -Title "Select OU" -PassThru

    if ($ou) {
        try {
            New-ADComputer -Name $computerName -Path $ou.DistinguishedName
            Write-Host "Computer $computerName created successfully in $($ou.Name)."
        } catch {
            Write-Host "Error creating computer: $_"
        }
    } else {
        Write-Host "OU selection was canceled."
    }
}

function Move-Computer {
    $computers = Get-Computers | Out-GridView -Title "Select Computer to Move" -PassThru
    $newOU = Get-OU | Out-GridView -Title "Select New OU" -PassThru

    if ($computers -and $newOU) {
        try {
            Move-ADObject -Identity $computers.DistinguishedName -TargetPath $newOU.DistinguishedName
            Write-Host "Computer moved to $($newOU.Name) successfully."
        } catch {
            Write-Host "Error moving computer: $_"
        }
    } else {
        Write-Host "Selection was canceled."
    }
}

function Delete-Computer {
    $computers = Get-Computers | Out-GridView -Title "Select Computer to Delete" -PassThru

    if ($computers) {
        try {
            Remove-ADComputer -Identity $computers.DistinguishedName -Confirm:$false
            Write-Host "Computer $($computers.Name) deleted successfully."
        } catch {
            Write-Host "Error deleting computer: $_"
        }
    } else {
        Write-Host "Computer deletion canceled."
    }
}

function Create-Contact {
    $contactName = Read-Host "Enter the contact name"
    $firstName = Read-Host "Enter the first name"
    $lastName = Read-Host "Enter the last name"
    $ou = Get-OU | Out-GridView -Title "Select OU" -PassThru

    if ($ou) {
        try {
            New-ADObject -Name $contactName `
                         -Type Contact `
                         -Path $ou.DistinguishedName `
                         -OtherAttributes @{'givenName'=$firstName; 'sn'=$lastName}
            
            Write-Host "Contact $contactName created successfully in $($ou.Name)."
        } catch {
            Write-Host "Error creating contact: $_"
        }
    } else {
        Write-Host "OU selection was canceled."
    }
}

function Delete-Contact {
    $contacts = Get-Contacts | Out-GridView -Title "Select Contact to Delete" -PassThru

    if ($contacts) {
        try {
            Remove-ADObject -Identity $contacts.DistinguishedName -Confirm:$false
            Write-Host "Contact $($contacts.Name) deleted successfully."
        } catch {
            Write-Host "Error deleting contact: $_"
        }
    } else {
        Write-Host "Contact deletion canceled."
    }
}

function Create-Group {
    $groupName = Read-Host "Enter the group name"
    $ou = Get-OU | Out-GridView -Title "Select OU" -PassThru

    if ($ou) {
        try {
            New-ADGroup -Name $groupName -Path $ou.DistinguishedName -GroupScope Global
            Write-Host "Group $groupName created successfully in $($ou.Name)."
        } catch {
            Write-Host "Error creating group: $_"
        }
    } else {
        Write-Host "OU selection was canceled."
    }
}

function Delete-Group {
    $groups = Get-Groups | Out-GridView -Title "Select Group to Delete" -PassThru

    if ($groups) {
        try {
            Remove-ADGroup -Identity $groups.DistinguishedName -Confirm:$false
            Write-Host "Group $($groups.Name) deleted successfully."
        } catch {
            Write-Host "Error deleting group: $_"
        }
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
        4 { Create-Computer }
        5 { Move-Computer }
        6 { Delete-Computer }
        7 { Create-Contact }
        8 { Delete-Contact }
        9 { Create-Group }
        10 { Delete-Group }
        11 { Write-Host "Exiting..."; exit }
        default { Write-Host "Invalid option. Please try again." }
    }
    
    Read-Host "Press Enter to continue"
} while ($true)
```

</details>

## LDAP Queries
These LDAP Queries will output the users and computers of the `entire` Domain

### LDAP Query - All users in OU's

```powershell
dsquery * "DC=sv,DC=swvt" -filter "(&(objectCategory=person)(objectClass=user))" | dsget user -dn
```

![image](https://github.com/user-attachments/assets/cc15687c-bbe7-4b3b-b452-cf0a1cb35c72)


### LDAP Query - All computers in OU's

```powershell
dsquery * "DC=sv,DC=swvt" -filter "(&(objectCategory=computer))" | dsget computer -dn
```
![image](https://github.com/user-attachments/assets/8cdb9e43-4e85-4392-a956-4d5c61250a00)

## DSMOD

### DSMOD - Add User to Group

```powershell
dsmove "CN=Jane Doe,OU=User,DC=sv,DC=swvt" -newparent "OU=Global,DC=sv,DC=swvt"
```

## DSMOVE

### DSMOVE - Move Object

```powershell
dsmove "CN=JD,OU=Benutzer,DC=sv,DC=swvt" -newparent "OU=Global,DC=sv,DC=swvt"
```

## DSRM

### DSRM - Remove Object

```powershell
dsrm "CN=Jane Doe,OU=User,DC=sv,DC=swvt"
```


## Powershell Script

### Own PowerShell Script

<details>
<summary></summary>

```powershell
# Import Active Directory module
Import-Module ActiveDirectory

function Select-ADComputer {
    $computers = Get-ADComputer -Filter * -Property IPv4Address | Select-Object Name, IPv4Address
    $selectedComputer = $computers | Out-GridView -Title "Select a Computer or Server" -PassThru
    if ($selectedComputer) {
        return $selectedComputer.IPv4Address
    } else {
        return Read-Host "Enter FQDN or IP address"
    }
}

function Open-RemotePSSession {
    $target = Select-ADComputer
    try {
        $session = New-PSSession -ComputerName $target -ErrorAction Stop
        Write-Host "Successfully connected to $target"
        Enter-PSSession -Session $session
    } catch {
        Write-Host "Failed to establish a session with $target"
    }
}

function Invoke-GPUpdate {
    $target = Select-ADComputer
    try {
        Invoke-Command -ComputerName $target -ScriptBlock { gpupdate /force } -ErrorAction Stop
        Write-Host "GPUpdate /force successfully executed on $target"
    } catch {
        Write-Host "Failed to execute GPUpdate /force on $target"
    }
}

function Invoke-GPResult {
    $target = Select-ADComputer
    try {
        Invoke-Command -ComputerName $target -ScriptBlock { gpresult /r } -ErrorAction Stop
    } catch {
        Write-Host "Failed to retrieve GPResult on $target"
    }
}

function Select-OU {
    $ou = Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName | Out-GridView -Title "Select an Organizational Unit" -PassThru
    return $ou.DistinguishedName
}

function Manage-User {
    param ($action)
    switch ($action) {
        "Create" {
            $username = Read-Host "Enter username"
            $password = Read-Host -AsSecureString "Enter password"
            $ou = Select-OU
            New-ADUser -Name $username -SamAccountName $username -AccountPassword $password -Path $ou -Enabled $true
        }
        "Delete" {
            $username = Read-Host "Enter username to delete"
            Remove-ADUser -Identity $username
        }
        "Move" {
            $username = Read-Host "Enter username to move"
            $ou = Select-OU
            Move-ADObject -Identity (Get-ADUser -Identity $username).DistinguishedName -TargetPath $ou
        }
        "ResetPassword" {
            $username = Read-Host "Enter username to reset password"
            $password = Read-Host -AsSecureString "Enter new password"
            Set-ADAccountPassword -Identity $username -NewPassword $password
        }
        "Update" {
            $username = Read-Host "Enter username to update"
            Set-ADUser -Identity $username -Title (Read-Host "Enter new title")
        }
    }
}

function Manage-Group {
    param ($action)
    switch ($action) {
        "Create" {
            $groupname = Read-Host "Enter group name"
            $ou = Select-OU
            New-ADGroup -Name $groupname -GroupScope Global -Path $ou
        }
        "Delete" {
            $groupname = Read-Host "Enter group name to delete"
            Remove-ADGroup -Identity $groupname
        }
        "Move" {
            $groupname = Read-Host "Enter group name to move"
            $ou = Select-OU
            Move-ADObject -Identity (Get-ADGroup -Identity $groupname).DistinguishedName -TargetPath $ou
        }
    }
}

function Manage-OU {
    param ($action)
    switch ($action) {
        "Create" {
            $ouname = Read-Host "Enter new OU name"
            $parentOU = Select-OU
            New-ADOrganizationalUnit -Name $ouname -Path $parentOU
        }
        "Delete" {
            $ou = Select-OU
            Remove-ADOrganizationalUnit -Identity $ou
        }
    }
}

function Manage-Computer {
    param ($action)
    switch ($action) {
        "Create" {
            $computername = Read-Host "Enter computer name"
            $ou = Select-OU
            New-ADComputer -Name $computername -Path $ou
        }
        "Delete" {
            $computername = Read-Host "Enter computer name to delete"
            Remove-ADComputer -Identity $computername
        }
        "Move" {
            $computername = Read-Host "Enter computer name to move"
            $ou = Select-OU
            Move-ADObject -Identity (Get-ADComputer -Identity $computername).DistinguishedName -TargetPath $ou
        }
    }
}

function Manage-Contact {
    param ($action)
    switch ($action) {
        "Create" {
            $contactname = Read-Host "Enter contact name"
            $ou = Select-OU
            New-ADObject -Name $contactname -Type Contact -Path $ou
        }
        "Delete" {
            $contactname = Read-Host "Enter contact name to delete"
            Remove-ADObject -Identity (Get-ADObject -Filter {Name -eq $contactname -and ObjectClass -eq 'contact'}).DistinguishedName
        }
        "Move" {
            $contactname = Read-Host "Enter contact name to move"
            $ou = Select-OU
            Move-ADObject -Identity (Get-ADObject -Filter {Name -eq $contactname -and ObjectClass -eq 'contact'}).DistinguishedName -TargetPath $ou
        }
    }
}

function Manage-Site {
    param ($action)
    switch ($action) {
        "Create" {
            $sitename = Read-Host "Enter new site name"
            New-ADReplicationSite -Name $sitename
        }
        "AssignServer" {
            $sitename = Read-Host "Enter site name"
            $servername = Read-Host "Enter server name"
            Set-ADReplicationSiteLink -Name $sitename -SitesIncluded $servername
        }
        "Delete" {
            $sitename = Read-Host "Enter site name to delete"
            Remove-ADReplicationSite -Identity $sitename
        }
    }
}

# Main script
while ($true) {
    $action = Read-Host "Select an action: User, Group, OU, Computer, Contact, Site, RemoteSession, GPUpdate, GPResult or Quit"
    if ($action -eq "Quit") { break }

    switch ($action) {
        "User" {
            $userAction = Read-Host "Select User action: Create, Delete, Move, ResetPassword, Update"
            Manage-User -action $userAction
        }
        "Group" {
            $groupAction = Read-Host "Select Group action: Create, Delete, Move"
            Manage-Group -action $groupAction
        }
        "OU" {
            $ouAction = Read-Host "Select OU action: Create, Delete"
            Manage-OU -action $ouAction
        }
        "Computer" {
            $computerAction = Read-Host "Select Computer action: Create, Delete, Move"
            Manage-Computer -action $computerAction
        }
        "Contact" {
            $contactAction = Read-Host "Select Contact action: Create, Delete, Move"
            Manage-Contact -action $contactAction
        }
        "Site" {
            $siteAction = Read-Host "Select Site action: Create, AssignServer, Delete"
            Manage-Site -action $siteAction
        }
        "RemoteSession" {
            Open-RemotePSSession
        }
        "GPUpdate" {
            Invoke-GPUpdate
        }
        "GPResult" {
            Invoke-GPResult
        }
        default {
            Write-Host "Invalid option selected."
        }
    }
}
```

</details>
