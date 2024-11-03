# Integrate GPOS

## GPOs Netshare


<details>
<summary>Alternative Script for GPO netshare</summary>

```powershell
# Import the Group Policy module
Import-Module GroupPolicy

# Define variables for the GPOs and the file shares
$GPOs = @(
    @{ Name = "GPO - Drive Mapping - Pool"; Path = "\\prod-loc1-dc1\Pool"; Groups = @() },
    @{ Name = "GPO - Drive Mapping - Intern"; Path = "\\prod-loc1-dc1\Intern"; Groups = @() },
    @{ Name = "GPO - Drive Mapping - Extern"; Path = "\\prod-loc1-dc1\Extern"; Groups = @() },
    @{ Name = "GPO - Drive Mapping - Promoter"; Path = "\\prod-loc1-dc1\Abteilungen\Promoter"; Groups = @("PR") },
    @{ Name = "GPO - Drive Mapping - Sekretariat"; Path = "\\prod-loc1-dc1\Abteilungen\Sekretariat"; Groups = @("SK") },
    @{ Name = "GPO - Drive Mapping - Buchhaltung"; Path = "\\prod-loc1-dc1\Abteilungen\Buchhaltung"; Groups = @("BU") }
)

# Loop through each GPO definition to create and configure them
foreach ($GPO in $GPOs) {
    # Create the GPO
    $newGPO = New-GPO -Name $GPO.Name

    # Create the drive mapping settings
    $driveMapping = New-GPDriveMap -GPO $newGPO -Action Create -Path $GPO.Path -DriveLetter 'P' # Change DriveLetter as needed

    # Assign the groups to the GPO
    foreach ($group in $GPO.Groups) {
        $groupDN = (Get-ADGroup -Filter { Name -eq $group }).DistinguishedName
        if ($groupDN) {
            Set-GPPermissions -Name $newGPO.Name -TargetType Group -TargetName $groupDN -PermissionLevel GpoEdit
        } else {
            Write-Host "Group '$group' not found."
        }
    }

    # Optionally: Link the GPO to an OU (replace 'OU=YourOU,DC=domain,DC=com' with your OU path)
    # New-GPLink -Name $newGPO.Name -Target 'OU=YourOU,DC=domain,DC=com'
}

Write-Host "GPOs created and configured successfully."
```
</details>

## GPO's

All GPO's in their corresponding Directory

![grafik](https://github.com/user-attachments/assets/4472f4b0-4d97-4b03-ac49-463ad8aa370c)

GPO's Working with User from "Promoters" (except Intern/Extern):

![grafik](https://github.com/user-attachments/assets/e9efe718-3288-4286-8e79-bdf317e667a4)

GPO's Working with User from "Sekretariat" (except Intern/Extern):

![grafik](https://github.com/user-attachments/assets/234e3439-2d38-497b-806e-7f42aab7f43a)



## GPO Desktop Shortcut
https://github.com/user-attachments/assets/fcbf101d-e915-4cd4-a7a0-3358074c6523

### GPO Association
![image](https://github.com/user-attachments/assets/861b1037-9336-425d-8030-25b8e24653a2)

### GPO Delegation
![image](https://github.com/user-attachments/assets/12e6cf02-33f0-4179-ad3c-e56cd5956c30)

### Linking
![image](https://github.com/user-attachments/assets/30f45ec5-9ebd-4dad-8d9b-63f3237ba806)

## GPO with WMI

### GPO Delegation
![image](https://github.com/user-attachments/assets/b1652bbf-b9e8-4734-b096-ff2157875fde)
![image](https://github.com/user-attachments/assets/61310d11-be08-402f-a3f3-86c6cde370ef)

### GPO Association
![image](https://github.com/user-attachments/assets/7646b3ae-469f-47ef-92f9-625e74751b7f)

### WMI Filter
![image](https://github.com/user-attachments/assets/c3f6fb20-76fd-4496-b175-1f03a7987798)

### GPO Txt Settings
![image](https://github.com/user-attachments/assets/8c0795e9-25f2-4f27-9df5-20e794c654a1)

### Control
![image](https://github.com/user-attachments/assets/be00c117-8fa6-4739-830c-4f26251a73c7)





