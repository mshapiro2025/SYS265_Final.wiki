# Milestone 2

## Network Configuration
```
IP: 172.16.1.20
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
* create `/etc/sudoers.d/sys265` and add `deployer ALL=(ALL) NOPASSWD: ALL` for passwordless elevation on remote Linux machines.
* Cache password for a key for longer using `eval $(ssh-agent)` then `ssh-add -t 14400`
* Create and copy an ssh key to the machines for management to allow for passwordless access.
* Install ansible on mgmt2 with `sudo apt install ansible sshpass python3-paramiko`
* Configure inventory.txt file is shown below:

![](https://i.imgur.com/oQZSCOB.png)

### Windows machines
* Create a deployer user with domain admin if not already created.
* From an administrative console run:
```
# Install ssh Server service
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'

# Setup ssh on windows
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

# Ansible-Playbook
Ansible has already been configured so this will only discuss the playbooks.

## Ansible services on util
* Make a new directory for the playbook and then make a new folder inside of the new directory named sites, which will contain the files for the site.
* the yml file can be found [here]()
* run with `ansible-playbook -i ../inventory.txt util nginx.yml`

## Ansible package management
## Ansible User management

