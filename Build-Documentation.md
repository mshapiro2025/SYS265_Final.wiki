# Milestone One

## [Configure FW](FW1)
1. Edit network adapters
2. Snapshot
3. Assign interfaces
4. Assign static IPs to WAN and LAN

## [Configure W1](W1)
1. Go to Network and Sharing Center -> Properties -> IPv4 -> Properties
2. Assign IP manually with DNS and default gateway of FW
3. Navigate to FW address in browser and log in with default credentials
4. In PFSense wizard, change FW hostname and search domain, change admin password, change primary DNS to 8.8.8.8
5. Change W1 hostname with File Explorer -> This PC -> Properties -> Change Settings under Computer name, domain, and workgroup settings -> Change
6. Add local admin with "Add, edit, or remove other users" -> skip all steps to add Microsoft account and fill in username, password, and security questions -> Change account type to Administrator
7. When DC1 is configured with DNS, change primary DNS address to DC1 and secondary to DC2
8. Go to Windows Defender Firewall -> Advanced Settings -> Inbound Rules -> Enable File and Printer Sharing (Echo Request - ICMPv4-In) and Outbound Rules -> Enable File and Printer Sharing (Echo Request - ICMPv4-Out)
9. When the domain is up, go to File Explorer -> This PC -> Properties -> Change Settings under Computer name, domain, and workgroup settings -> Change -> enter domain name -> enter domain admin credentials

## [Configure W2](W2)
1. Go to Network and Sharing Center -> Properties -> IPv4 -> Properties
2. Assign IP manually with DNS and default gateway of FW
3. Change W1 hostname with File Explorer -> This PC -> Properties -> Rename
4. Add local admin with "Add, edit, or remove other users" -> skip all steps to add Microsoft account and fill in username, password, and security questions -> Change account type to Administrator
5. When DC1 is configured with DNS, change primary DNS address to DC1 and secondary to DC2
6. Go to Windows Defender Firewall -> Advanced Settings -> Inbound Rules -> Enable File and Printer Sharing (Echo Request - ICMPv4-In) and Outbound Rules -> Enable File and Printer Sharing (Echo Request - ICMPv4-Out)
7. When the domain is up, go to File Explorer -> This PC -> Properties -> Change Settings under Computer name, domain, and workgroup settings -> Change -> enter domain name -> enter domain admin credentials

## [Configure DC1 with AD and DNS](DC1)
1. Use sconfig to configure network settings, change name, and set update to manual.
2. Reboot
3. Install AD using `Install-WindowsFeature AD-Domain-Services -IncludeManagmentTools`
4. Install Forest using `Install-ADDSForest -DomainName placeholder.local`
5. reboot
6. Login with AD account

## [Configure DC2 with AD and DNS](DC2)
1. Use sconfig to configure network settings, change name, and set update to manual
2. Reboot
3. Install AD with 'Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools' + 'Get-Command -Module ADDSDeployment' + 'Set-DnsClientServerAddress -InterfaceAlias <Ethernet> -ServerAddresses <IP address for DC1>' + 'Install-ADDSDomainController -InstallDns -Credential (Get-Credential <Domain Name\Administrator>) -DomainName <DomainName> -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "<Administrator Password>" -Force)'
4. Confirm with 'Get-ADDomainController'

## [Configure MGMT](MGMT1)
1. Configure network settings and hostname.
2. Reboot.
3. Join to domain.
4. Reboot and login to Domain Admin Account.
5. On MGMT Install Remote Server Adminstration Tools > Role Adminstration Tools > AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, File Services Tools.
6. Add DC1 to the list of servers.
7. Configure adm and unprivileged accounts.
8. Add reverse lookup zone in DNS manager.
9. Add A records for machines on network.
