# Install
```
sudo apt install certbot python3-certbot-nginx
```

# Create a ssl

`First set DNS to server for example.com`
```
certbot --nginx -d example.com
```

# Renew
```
crontab -e
```
```crontab
0 */6 * * * sudo /usr/bin/certbot -q renew
```
