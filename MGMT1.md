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