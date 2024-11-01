# DC3(Core) Information
- DC3 IP address: `192.168.60.20`
- Subnet mask: `255.255.255.0`
- DNS server: `192.168.50.20`
- DNS server: `192.168.50.30`
- Default gateway: `192.168.60.1`
- Computer Name: `PROD-LOC2-D3`
- Domain `sv.swvt`

# Commands used

## Rename and add Computer

   ```powershell
   Rename-Computer -NewName "PROD-LOC2-D3"
   Add-Computer -DomainName "sv.swvt" -Credential sv\administrator
   Restart-Computer
   ```

## Configure Adapter

   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.60.20 -PrefixLength 24 -DefaultGateway 192.168.60.1
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("192.168.50.20", "192.168.50.30")
   ```

## Install AD DS Role

   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   ```

## Promote DC3 to Domain Controller

   ```powershell
   Install-ADDSDomainController -DomainName "sv.swvt" -InstallDNS -Credential (Get-Credential)
   ```

## Check Domain Controller Replication

   ```powershell
   Get-ADReplicationPartnerMetadata -Target PROD-LOC2-D3
   ```

## Run AD-DS Diagnostic

   ```powershell
   dcdiag /v
   ```
https://github.com/user-attachments/assets/35a5d01f-8d8f-40e2-a8cb-be39e75913b7


## (Alternatively) Add PROD-LOC2-DC3 to Server Manager
Add PROD-LOC2-DC3 to Server Manager under "All Servers" to remotely install the AD-DS roles and DNS and promote per remote.

# Control
![image](https://github.com/user-attachments/assets/4a732cc4-1f6a-4960-aace-1766279f2b87)


