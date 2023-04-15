# Milestone 2

## Network Configuration
```
IP: 172.16.1.14
Gateway: 172.16.1.2
Subnet: 255.255.255.0
DNS1: 172.16.1.12
DNS2: 172.16.1.13
```

## Instal ansible and set up ssh.
### Linux Machines
* Make deployer users on Linux machines for remote management use the same password and add to sudo or wheel groups.
* On mgmt2 using the deployer user do `ssh-keygen -t rsa -c "SYS265"`
* For each machine, do `ssh-copy-id deployer@"machine name"`
* create `/etc/sudoers.d/sys265` and add `deployer ALL=(ALL) NOPASSWD: ALL` for passwordless elevation.
* Cache password for a key for longer using `eval $(ssh-agent)` then `ssh-add -t 14400`
* Create and copy an ssh key to the machines for management to allow for passwordless access.