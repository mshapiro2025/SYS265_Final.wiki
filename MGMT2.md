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
# Linux-admins group
* Using ad users and computers, add a new group named Linux-admins.
* Add the admin user to this group.


# Ansible-Playbook
 Ansible has already been configured so this will only discuss the playbooks.

## Ansible services on util
* Make a new directory for the playbook and then make a new folder inside of the new directory named sites, which will contain the files for the site.
* the yml file can be found [here](https://github.com/mshapiro2025/SYS265_Final/blob/main/ansible/nginx.yml)
* run with `ansible-playbook -i ../inventory.txt util nginx.yml`

## Ansible package management
### Using yum to install a package:
* Copy the following into a yml file.
```
- name: Install yum package
  hosts: dhcp 

  tasks:
  - name: install apache httpd
    yum:
      name: httpd
      state: present
    become: true
```
* Run the playbook `ansible-playbook -i inventory.txt yum_install_apache.yml`
* This will install the httpd package using yum on dhcp.

### Using apt to install a package
* Copy the following to a yml file.
```
- name: Install apache httpd
  apt:
    name: apache2
    state: present
  become: true

```
* Run the playbook `ansible-playbook -i inventory.txt install_apache_apt.yml`
* This will install the apache2 package using apt.

## Ansible User management
### New linux local user
* install whois to make passwords `apt install whois`
* make a password with `mkpasswd --method-sha-256`
* Copy the below to a yml file.
```
- name: Add new Linux Local User 
  hosts: dhcp
  
  tasks:
    - name: Add user 'SYS265.Ansible'
      user:
        name: SYS265.ansible
        groups: wheel
        append: yes
        shell: /bin/bash
        password: '$5$CnCR.sc4dN2agXA$SO5UMIozW7Cm9MY2B4w27Wk39XcvTM49cReugGNjrX/'
        generate_ssh_key: yes
        ssh_key_file: '/home/SYS265.ansible/.ssh/id_rsa'
      become: true
```
* run the playbook with `ansible-playbook -i inventory.txt add_linux_user.yml`

### New Windows Domain User
* copy the following to the yml file:
```
- name: add windows domain user
  hosts: dc1-placeholder

  tasks:
  - name: Add ansible user to windows domain
  win_domain_user:
    name: ansible
    password: system265!
    state: present
    upn: "ansible@placeholder.local"
    groups:
      - Domain Users
    path: "cn=users, dc=placeholder, dc=local"

```
* Run the playbook with `ansible-playbook -i inventory.txt windows_domain_user.yml -u deployer@placeholder.local --ask-pass`


