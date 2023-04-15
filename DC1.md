# Milestone 1

## Network Configuration
```
IP: 172.16.1.12
Gateway: 172.16.1.2
Subnet: 255.255.255.0
DNS1: 172.16.1.2
```

## Configure DC1 with AD and DNS
1. Use sconfig to configure network settings, change name, and set update to manual.
2. Reboot
3. Install AD using `Install-WindowsFeature AD-Domain-Services -IncludeManagmentTools`
4. Install Forest using `Install-ADDSForest -DomainName placeholder.local`
5. reboot
6. Login with AD account

# Milestone 2

## SSH Configuration
* Configuration is [here](https://github.com/mshapiro2025/SYS265_Final/wiki/MGMT2#windows-machines)