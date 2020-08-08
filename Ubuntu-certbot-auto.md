### Before
Before starting work on this task, I assume you already have:

Running Ubuntu system with sudo privileges shell access.
A domain name registered and pointed to your server’s public IP address. For this tutorial, we use example.com and www.example.com, which is pointed to our server.
Running Nginx web server with VirtualHost configured for example.com and www.example.com for Port 80.

-----
### Install
```
sudo wget https://dl.eff.org/certbot-auto -O /usr/sbin/certbot-auto
sudo chmod a+x /usr/sbin/certbot-auto
```

-----
### Add
```
sudo certbot-auto --nginx -d [domain1.com] [sub.domain2.com]
```

-----
### Auto renew
```
0 2 * * * sudo /usr/sbin/certbot-auto -q renew
```