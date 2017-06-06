 1 - [Install Chan-SCCP in asterisk.](https://github.com/Omid-Mohajerani/SCCP-Asterisk/wiki/Installing-CHAN-SCCP-in-Asterisk) 

 2 - [Run DHCP Server and set TFTP option.](https://github.com/Omid-Mohajerani/SCCP-Asterisk/wiki/DHCP-Server-in-CENTOS-6---TFTP-option)

 3 - [Run TFTP Server](https://github.com/Omid-Mohajerani/SCCP-Asterisk/wiki/TFTP-in-Centos-6) 

 **4 -  Download Cisco phone 7937 Firmware and put in TFTP folder in /var/lib/tftpboot**

    wget -c https://github.com/Omid-Mohajerani/SCCP-Asterisk/blob/master/7937.tar.gz?raw=true
    tar -xvf 7937.tar.gz -C /var/lib/tftboot/

 **5 - Reboot Cisco Phone.Press # while rebooting and then press "123456789*0#". It will load SCCP firmware.**

  **6 - define sccp device in /etc/asterisk/sccp_hardware.conf**

    [SEP0021A084DCC3]
    description = Omid Mohajerani
    devicetype = 7960
    park = off
    button = speeddial,Helpdesk, 98112		 		; Add SpeedDial to Helpdesk (without hint)
    button = line, 98021
    button= feature,Private Call,privacy,callpresent		;set channel variable SKINNY_PRIVATE to 1 if 
    feature is enabled
    button= feature,DND Busy,DND,busy				;set dnd status to busy
    button= feature,DND Silent,DND,silent				;set dnd status to silent
    button= feature,Record calls,monitor				;record calls using automon (asterisk >= 
    1.6 only)
    button= feature,call forward to *54,cfwdAll,*54			;forward all calls to *54
    button = speeddial,Phone 1 Line 1, 98011, 98011@hints
    button = speeddial,Phone 1 Line 2, 98012, 98012@hints
    type = device
    keepalive = 60
    ;tzoffset = +2
    transfer = on
    park = on
    cfwdall = off
    cfwdbusy = off
    cfwdnoanswer = off
    directed_pickup = on
    directed_pickupcontext = from-internal-xfer
    directed_pickupmodeanswer = on
    imageversion = P00405000700
    deny=0.0.0.0/0.0.0.0
    permit=192.168.0.10/255.255.255.255
    dndFeature = on
    nat=auto
    directrtp=off
    earlyrtp = progress
    private = on
    mwilamp = on
    mwioncall = off
    setvar=testvar=value
    cfwdall = on

 **7 - Define extension in sccp_extensions.conf**

    [98021]
    id = 1000
    type = line
    pin = 1234
    label = Phone 2 Line 1
    description = Line 98021
    mailbox = 10021
    cid_name = MY CID
    cid_num = 98021
    accountcode=79021
    callgroup=1,3-4
    pickupgroup=1,3-5
    context = from-internal-xfer
    incominglimit = 2
    transfer = on
    vmnum = 600
    trnsfvm = 1000
    secondary_dialtone_digits = 9
    secondary_dialtone_tone = 0x22
    musicclass=default
    language=en
    echocancel = on
    silencesuppression = off
    setvar=testvar2=my value
    