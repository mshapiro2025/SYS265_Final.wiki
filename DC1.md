# Milestone 1

## Configure DC1 with AD and DNS
1. Use sconfig to configure network settings, change name, and set update to manual.
2. Reboot
3. Install AD using `Install-WindowsFeature AD-Domain-Services -IncludeManagmentTools`
4. Install Forest using `Install-ADDSForest -DomainName placeholder.local`
5. reboot
6. Login with AD account