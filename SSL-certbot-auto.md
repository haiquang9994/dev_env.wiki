# Install
```
wget https://dl.eff.org/certbot-auto &&
chmod a+x ./certbot-auto
mv ./certbot-auto /usr/local/bin/certbot-auto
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

# Crontab `At minute 0 past every 6th hour.`
```
0 */6 * * * certbot-auto renew >> ~/log/ssl-renew.log && service nginx reload >> ~/log/ssl-renew.log
```
