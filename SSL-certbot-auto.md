# Install
```
sudo wget https://dl.eff.org/certbot-auto -O /usr/sbin/certbot-auto
sudo chmod a+x /usr/sbin/certbot-auto
```

# Create a ssl

First set DNS to server for example.com
```
certbot-auto --nginx -d example.com
```

# Renew
```
certbot-auto renew && service nginx reload
```

# Script renew `file /root/renew_ssl`
```
sudo /usr/sbin/certbot-auto renew
sudo service nginx reload
echo $(date +'%H:%M %m/%d/%Y')
echo - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

# Crontab `At minute 0 past every 6th hour.`
```
0 */6 * * * /root/renew_ssl
```
