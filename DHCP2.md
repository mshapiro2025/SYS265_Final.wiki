Nmtui to set address and hostname
Useradd -m placeholder
Passwd placeholder
Usermod -aG wheel placeholder
Sudo yum install dhcp
Nano /etc/dhcp/dhcpd.conf
Systemctl start dhcpd
Systemctl enable dhcpd
Firewall-cmd –add-service=dhcp –permanent
Firewall-cmd –reload
Add DNS records on MGMT01
