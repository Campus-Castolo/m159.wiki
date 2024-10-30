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
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.60.20, 192.168.60.30
   ```

# Control

Here’s the full set of commands to configure and promote DC3 as a domain controller in your domain `sv.swvt`, assuming:






2. **Rename Server** (if needed):


3. **Join Domain**:

   ```powershell
   Add-Computer -DomainName "sv.swvt" -Credential sv\administrator
   Restart-Computer
   ```

4. **Install AD DS Role**:

   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   ```

5. **Promote DC3 to Domain Controller**:

   ```powershell
   Install-ADDSDomainController -DomainName "sv.swvt" -InstallDNS -Credential (Get-Credential)
   ```

   After running this command, you’ll be prompted to enter credentials for an account with domain admin rights.

6. **Check Domain Controller Replication**:

   After the installation, use this command to verify replication:

   ```powershell
   Get-ADReplicationPartnerMetadata -Target DC3
   ```

7. **Run DC Diagnostics**:

   This command helps ensure the new DC is functioning properly:

   ```powershell
   dcdiag /v
   ```

These commands will set up DC3 with the given network settings, join it to the domain, install AD DS, and promote it as a core domain controller.