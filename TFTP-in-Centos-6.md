 
    yum install tftp tftp-server xinitd

    vim /etc/xinetd.d/tftp
     service tftp
     {
            socket_type             = dgram
            protocol                = udp
            wait                    = yes
            user                    = root
            server                  = /usr/sbin/in.tftpd
            server_args             = -s /var/lib/tftpboot
            disable                 = no
            per_source              = 11
            cps                     = 100 2
            flags                   = IPv4
     }

     service xinetd start
     chkconfig xinetd on