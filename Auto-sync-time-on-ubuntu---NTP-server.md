### Installing NTP on host server
```
apt install ntp
```

Check ntp
```
sntp --version
```

### Configure NTP server
```
vim /etc/ntp.conf
```
After install ntp, default config like
```
pool 0.ubuntu.pool.ntp.org iburst
pool 1.ubuntu.pool.ntp.org iburst
pool 2.ubuntu.pool.ntp.org iburst
pool 3.ubuntu.pool.ntp.org iburst
```

### Get ntp config at https://support.ntp.org/

### Restart NTP service
```
service ntp restart
```

### Allow NTP in firewall
```
ufw allow ntp
```
```
ufw status
```

### Test time
```
date
```

Note: Original URL: https://linuxways.net/ubuntu/how-to-configure-an-ntp-server-on-ubuntu-20-04-lts-and-sync-a-clock/