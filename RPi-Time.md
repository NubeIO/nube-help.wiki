## Update Time Server (NTP)
make sure timezone is set in `raspi-config` or other time tools.
check with 
```
timedatectl
```

1. `sudo nano /etc/systemd/timesyncd.conf`
2. then add the line like follows:
    ```
    [Time]
    NTP=your.server.here
    ```
3. reboot (or restart time services)
4. wait a few mins after reboot and check sync with
    `timedatectl`
5. if `System clock synchronized: no` then:  
    `sudo timedatectl set-ntp true`  
    and reboot
