# Milestone 2

## Configuring UTIL
- nmtui: IP address of 172.16.1.15/24, DNS of 172.16.1.12 and 13, search domain of placeholder.local, hostname of util-placeholder
- sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
- realm join --user=admin@placeholder.local placeholder.local
- realm list

## Sudo linux-admins group
* Add `%PLACEHOLDER\\linux-admins ALL=(ALL) ALL` to `/etc/sudoers.d/sys265`