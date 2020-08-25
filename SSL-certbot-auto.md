# Install
```
sudo apt install certbot python3-certbot-nginx
```

# Create a ssl

First set DNS to server for example.com
```
certbot --nginx -d example.com
```

# Renew
```
0 */6 * * * certbot -q renew
```
