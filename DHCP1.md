# Milestone 2

## Configuring DHCP1

- nmtui to set address and hostname
- useradd -m placeholder
- passwd placeholder
- usermod -aG wheel placeholder
- Add DNS records on MGMT01

## Installing and Configuring Redundant DHCP

- sudo yum install dhcp
- nano /etc/dhcp/dhcpd.conf
![](https://i.imgur.com/8d5Sz0t.png)
- systemctl start dhcpd
- systemctl enable dhcpd
- firewall-cmd –add-service=dhcp –permanent
- firewall-cmd –reload