# Rocky Linux 9.1

STATE = working

### Known fail with release 5.6.1

Root cause = important change: dma-buf-map.h is changed to iosys-map.h  
source: hhttps://github.com/displaylink-rpm/displaylink-rpm/issues/232#issuecomment-1374946146 
  
Solution is https://github.com/displaylink-rpm/displaylink-rpm/issues/232#issuecomment-1374946146 a modified version of evdi_gem.c  

### Multiple USB screens

When using multiple usb screens it may be required to modify /usr/lib/systemd/system/displaylink-driver.service to read as per below, appending `initial_device_count:1` to `modprobe evdi`

    [Unit]  
    Description=DisplayLink Driver Service  
    After=display-manager.service  
    Conflicts=getty@tty7.service  

    [Service]  
    ExecStartPre=/sbin/modprobe evdi initial_device_count:1  
    ExecStart=/usr/libexec/displaylink/DisplayLinkManager  
    Restart=always  
    WorkingDirectory=/usr/libexec/displaylink  
    RestartSec=5  

### when using SELINUX with secure_mode_insmod

    [Unit]  
    Description=DisplayLink Driver Service  
    After=display-manager.service  
    Conflicts=getty@tty7.service  

    [Service]  
    ExecStartPre=/usr/sbin/setsebool secure_mode_insmod 0  
    ExecStartPre=/sbin/modprobe evdi initial_device_count:1  
    ExecStartPre=/usr/sbin/setsebool secure_mode_insmod 1  
    ExecStart=/usr/libexec/displaylink/DisplayLinkManager  
    Restart=always  
    WorkingDirectory=/usr/libexec/displaylink  
    RestartSec=5  

### with SECUREBOOT

from /var/lib/dkms/evdi/<version>/source/
enter any password when it is requested during the process, repeat it once, enter it again at reboot to enroll the key

#### MUST BE RUN AFTER EVERY KERNEL UPGRADE

    openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=Displaylink/"  
    mokutil --import MOK.der  
    modinfo -n evdi /lib/modules/$(uname -r)/extra/evdi.ko.xz  
    unxz $(modinfo -n evdi)  
    /usr/src/kernels/$(uname -r)/scripts/sign-file sha256 ./MOK.priv ./MOK.der /lib/modules/$(uname -r)/extra/evdi.ko  
    xz -f /lib/modules/$(uname -r)/extra/evdi.ko  
  
    reboot


