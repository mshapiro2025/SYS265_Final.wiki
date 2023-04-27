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