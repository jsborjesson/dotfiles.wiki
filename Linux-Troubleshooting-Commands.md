An inspirational list of commands to find an entrypoint to debug problems on Linux servers.

## Is the port open?

    nmap -p 3000 192.168.0.240

## Is something running on a schedule?

    crontab -l
    
    systemctl list-timers

## Is something up with a filesystem?

    mount

    cat /etc/fstab

    fsck

    fuser -v