# Milestone 1

## Network Configuration
```
IP: 172.16.1.13
Gateway: 172.16.1.2
Subnet: 255.255.255.0
DNS1: 172.16.1.2
```

## Configure DC2 with AD and DNS
1. Use sconfig to configure network settings, change name, and set update to manual
2. Reboot
3. Install AD with 'Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools' + 'Get-Command -Module ADDSDeployment' + 'Set-DnsClientServerAddress -InterfaceAlias <Ethernet> -ServerAddresses <IP address for DC1>' + 'Install-ADDSDomainController -InstallDns -Credential (Get-Credential <Domain Name\Administrator>) -DomainName <DomainName> -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Administrator Password>" -Force)'
4. Confirm with 'Get-ADDomainController'

# Milestone 2

## SSH Configuration
* Configuration is [here](https://github.com/mshapiro2025/SYS265_Final/wiki/MGMT2#windows-machines)