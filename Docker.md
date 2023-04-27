# Milestone 3

# Configuring Docker-Placeholder
1. nano /etc/netplan/00-installer-config.yaml
2. sudo netplan apply 
3. ip addr
4. sudo useradd -m placeholder
5. sudo passwd placeholder
6. usermod -aG adm placeholder
7. usermod -aG sudo placeholder
8. sudo nano /etc/cloud/cloud.cfg > preserve_hostname: true
9. sudo nano /etc/hostname > change hostname
10. sudo nano /etc/ssh/sshd_config > PermitRootLogin no
11. sudo systemctl restart sshd
12. reboot

## Mediawiki with docker-compose

13. sudo apt update
14. sudo apt upgrade
15. sudo apt install apt-transport-https ca-certificates curl software-properties-common
16. curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
17. sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
18. apt-cache policy docker-ce
19. sudo apt install docker.io
20. sudo usermod -aG docker placeholder
21. sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
22. wget https://raw.githubusercontent.com/mshapiro2025/SYS265_Final/main/docker/docker-compose.yml
23. wget https://raw.githubusercontent.com/mshapiro2025/SYS265_Final/main/docker/LocalSettings.php
22. docker-compose -f docker-compose.yml up -d