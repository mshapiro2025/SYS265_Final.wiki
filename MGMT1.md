# Milestone 1

## Network Configuration
```
IP: 172.16.1.14
Gateway: 172.16.1.2
Subnet: 255.255.255.0
DNS1: 172.16.1.12
DNS2: 172.16.1.13
```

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



## Configure GPO for W1 and W2 with RDP
1. Go to Active Directory Users and Computers
2. Create a new GPO
3. Create a group within that GPO
4. Go to Computers
5. Right-click W1 and W2 and add them to the new group
6. Go to Group Policy Management
7. Create a new Group Policy and link it to the new GPO
8. Enable Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections

# Linux-admins group
* Using ad users and computers, add a new group named Linux-admins.
* Add the admin user to this group.


