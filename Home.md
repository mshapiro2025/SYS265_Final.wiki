# Welcome to the SYS265_Final wiki!

## Milestone Videos
* [Milestone 1](https://drive.google.com/file/d/10XiAwp4BFD1M054fvxHnFKE2IrMkMDML/view?usp=sharing)
* [Milestone 2](https://drive.google.com/file/d/1svBDXYsDtJvM_2lfEwHSXTs4UGF74zZw/view?usp=sharing)
* [Milestone 3](https://drive.google.com/file/d/1WPxEZD9SF-5tyuKgPk3QhXnbbQMIJSYo/view?usp=sharing)

## rvtm
| Requirement | Description | Test |
|-------------|-------------|------|
|Routing Works|Sytems can talk to one another and route to the internet.|[1](https://github.com/mshapiro2025/SYS265_Final/wiki/1#testing-routing)|
|Domain users created|Domain users are created and have appropriate permissions.| [2](https://github.com/mshapiro2025/SYS265_Final/wiki/1#testing-domain-joined-workstations)     |
|Redundant ADDS|Redundat ADDS such that either could be done and that domain servicers are still provided.|[3](https://github.com/mshapiro2025/SYS265_Final/wiki/1#testing-redundant-adds--dns)|
|Redundant Linux DHCP|DHCP1 and DHCP2 provide redundant DHCP services to the LAN.|[4](https://github.com/mshapiro2025/SYS265_Final/wiki/2#redundant-dhcp-configured-on-dhcp1-and-dhcp2) |
|Ansible Controller and Nodes Configured|Ansible is configured and can control the entire domain, with the exception of Windows workstations and the firewall.|[5](https://github.com/mshapiro2025/SYS265_Final/wiki/2#ansible-configured-on-manged-on-mgtmt2) |
| Util is domain joined|Util is domain joined and can be logged into by a domain user. Members of Linux admins have sudo|[6](https://github.com/mshapiro2025/SYS265_Final/wiki/2#util-is-domain-joined), [10](https://github.com/mshapiro2025/SYS265_Final/wiki/final#linux-admin-group)|
|MGMT02 configured|MGMT2 is configured with ansible installed| [5](https://github.com/mshapiro2025/SYS265_Final/wiki/2#ansible-configured-on-manged-on-mgtmt2)|
|Docker service deployed|Mediawiki is configured through docker-compose and can be accessed via W1|[8](https://github.com/mshapiro2025/SYS265_Final/wiki/Docker#mediawiki-with-docker-compose)|
|DFS based profiles|Domain group policy created that moves W1 and W2 user profiles and home directories to a DFS share.|[11](https://github.com/mshapiro2025/SYS265_Final/wiki/final#dfs-deployment-and-replication)
|Ansible Services|Ansible playbooks that install services using yum and apt. | [7](https://github.com/mshapiro2025/SYS265_Final/wiki/final#ansible-services)|
|Ansible Users|Ansible playbooks that add Linux local users and Domain Users |[9](https://github.com/mshapiro2025/SYS265_Final/wiki/final#ansible-users) |
|Group Policy Completed|RDP group policy that allows w1 to rdp to w2|[12](https://github.com/mshapiro2025/SYS265_Final/wiki/final#group-policy) |


## [[Build Documentation]]
* [[FW1]]
* [[DC1]]
* [[DC2]]
* [[MGMT1]]
* [[W1]]
* [[W2]]
* [[MGMT2]]
* [[DHCP1]]
* [[DHCP2]]
* [[UTIl]]
* [[DFS1]]
* [[DFS2]]
* [[Docker]]

## [Network Map](https://github.com/mshapiro2025/SYS265_Final/blob/main/SYS265%20Final.jpeg)