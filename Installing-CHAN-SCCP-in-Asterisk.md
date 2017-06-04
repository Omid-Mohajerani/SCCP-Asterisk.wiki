 **1 - Download and install Chan-SCCP.**

    cd /usr/src/
    git clone https://github.com/chan-sccp/chan-sccp chan-sccp_master
    cd chan-sccp_master
    ./configure --enable-conference
    make -j2
    make install

 **2 - Unload skinny module and load SCCP module.**

    vim /etc/asterisk/modules.conf
     noload => chan_skinny.so
     load => chan_sccp.so

 **3 - copy sample files to asterisk folder.**

    cp sccp.conf.freepbx /etc/asterisk/sccp.conf
    cp sccp_extensions.conf.freepbx /etc/asterisk/sccp_extensions.conf
    cp sccp_hardware.conf.freepbx /etc/asterisk/sccp_hardware.conf