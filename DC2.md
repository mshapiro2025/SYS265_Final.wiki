# Milestone 1

## Configure DC2 with AD and DNS
1. Use sconfig to configure network settings, change name, and set update to manual
2. Reboot
3. Install AD with 'Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools' + 'Get-Command -Module ADDSDeployment' + 'Set-DnsClientServerAddress -InterfaceAlias <Ethernet> -ServerAddresses <IP address for DC1>' + 'Install-ADDSDomainController -InstallDns -Credential (Get-Credential <Domain Name\Administrator>) -DomainName <DomainName> -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Administrator Password>" -Force)'
4. Confirm with 'Get-ADDomainController'