# Ansible Services
* After installing using the playbook We can use ansible and systemctl to see if the installed services are installed.
* Below shows the expected results for the apt apache2 installation:
![](https://i.imgur.com/ws0Wqco.png)
* Below shows the expected rulsts for the yum httpd installation:
![](https://i.imgur.com/jDqJs1j.png)

## Ansible service on util
* The service on util is a webserver so showing that the playbook runs correctly and the webserver is accessible shows that it is working.
* Below shows the expected output of the ansible playbook.
![](https://i.imgur.com/MU6OhXe.png)
* Below shows the expected output of the webserver:
![](https://i.imgur.com/KJe84Jq.png)

# Ansible users

## Ansible linux user:
* The creation of the ansible linux user can be tested by ssh into the system of which they were added and using whoami to confirm.
* The expected outcome of this is shown below:
![](https://i.imgur.com/soyl2UL.png)
![](https://i.imgur.com/D2UPTzj.png)

## Ansible domain user:
* The creation of the ansible domain user can be seen by it being visible in user and computers and can be logged into on a domain system.
* The expected outcome of attempting to login as the new user is show below:
![](https://i.imgur.com/6yGwx7C.png)
![](https://i.imgur.com/Y9UXaSs.png)

# Linux-admin group
* The successful elevation to root of a domain member of the linux admin group shows that the linux admins have root access:
* This can be shown below:
![](https://i.imgur.com/fIt4Be1.png)

# Dockerized CMS - Mediawiki
* The Dockerized content management system is Mediawiki with a MariaDB database. 
* Below shows the expected webpage when the Docker container is running:
![](https://i.imgur.com/1pwgA1W.png)

# Group Policy

## Remote Desktop Between Workstations
* W1 and W2 are able to remote desktop to one another, but not to other systems.
* Below shows the expected output of W1 RDPing to W2:
![](https://i.imgur.com/7T4kwLJ.png)
* Below shows the expected output of W2 RDPing to W1:
![](https://i.imgur.com/bqnKHAr.png)
* Below shows the expected output of W1 RDPing in to MGMT1:
![](https://i.imgur.com/iGnqyrw.png)

## Dfs Deployment and Replication
Below shows the replication of data to servers through DFS management:
<img width="849" alt="image" src="https://user-images.githubusercontent.com/89802550/235049880-e3fa248b-8033-4a8c-899d-47f14a703d53.png"><img width="933" alt="image" src="https://user-images.githubusercontent.com/89802550/235050086-9e3ae714-4023-409c-af33-b2815a155ab9.png"><img width="954" alt="image" src="https://user-images.githubusercontent.com/89802550/235050163-9589efb6-6f79-4868-82f0-b30ad8afd5fe.png">