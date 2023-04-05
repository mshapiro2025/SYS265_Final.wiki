# Milestone One

## Configure FW

## Configure DC1 with AD and DNS
1. Use sconfig to configure network settings, change name, and set update to manual.
2. Reboot
3. Install AD using `Install-WindowsFeature AD-Domain-Services -IncludeManagmentTools`
4. Install Forest using `Install-ADDSForest -DomainName placeholder.local`
5. reboot
6. Login with AD account

## Configure MGMT
1. Configure network settings and hostname.
2. Reboot.
3. Join to domain.
4. Reboot and login to Domain Admin Account.
5. On MGMT Install Remote Server Adminstration Tools > Role Adminstration Tools > AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, File Services Tools.
6. Add DC1 to the list of servers.
7. Configure adm and unprivileged accounts.
8. Add reverse lookup zone in DNS manager.
9. Add A records for machines on network.

## Configure Workstations
