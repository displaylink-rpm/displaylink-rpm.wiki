# Rocky Linux 9.1

STATE = working

### Known fail with release 5.6.1

Root cause = important change: dma-buf-map.h is changed to iosys-map.h  
source: https://rpa.st/CPLA#1L53  
  
Solution is https://rpa.st/BUCQ a modified version of evdi_gem.c  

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



