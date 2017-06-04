 **1- Installing DHCP**

    yum -y install dhcp

 **2 - Defining the interface that DHCP server will serve IP on.** 

    vim /etc/sysconfig/dhcpd
     DHCPDARGS=eth0
 
 **3 - DHCP Configuration and TFTP option. (Our Server IP address is 192.168.0.1)**

    vim /etc/dhcp/dhcpd.conf

     option domain-name "miniatel.com";
     option domain-name-servers miniatel.com, ns2.miniatel.com;
     default-lease-time 3600;
     max-lease-time 7200;
     authoritative;

     subnet 192.168.0.0 netmask 255.255.255.0 {
     option routers                  192.168.0.1;
     option subnet-mask              255.255.255.0;
     option domain-search            "miniatel.com";
     option domain-name-servers      192.168.0.1;
     range   192.168.0.10   192.168.0.20;
     option tftp-server-name "192.168.0.1";
     }