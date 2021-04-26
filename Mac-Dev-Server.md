# Install Brew
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
---

# Install git + bash-completion
```bash
brew install git bash-completion
```
---

# Install nginx
```bash
brew install nginx
brew services start nginx
```

#### /usr/local/etc/nginx/php_params
```bash
include fastcgi_params;

fastcgi_split_path_info ^(.+\.php)(/.+)$;
fastcgi_param PATH_INFO $fastcgi_path_info;
fastcgi_param PATH_TRANSLATED $document_root$fastcgi_path_info;
fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
```

#### /usr/local/etc/nginx/php73_params
```bash
include php_params;

fastcgi_pass 127.0.0.1:9000;
```

#### /usr/local/etc/nginx/nginx.conf
```bash
include /Users/light/Developer/vhosts/*.conf;
```

#### Bug upload image 500 /usr/local/etc/nginx/nginx.conf
```bash
client_max_body_size 100M;
client_body_temp_path /Users/light/Developer/tmp;
include /Users/light/Developer/vhosts/*.conf;
```
---

# Install PHP@7.3
```bash
brew install php@7.3
brew link php@7.3
brew services start php@7.3
```
#### Install php-redis
```bash
export PATH="/usr/local/Cellar/php@7.3/7.3.17_1/bin:$PATH"
```
```bash
pecl install redis
```
---

# Install Redis
```bash
brew install redis
brew services start redis
```
---

# Install Mysql
```bash
brew install mysql@5.7
brew services start mysql@5.7
```
---

# Install dnsmasq
```bash
brew install dnsmasq &&
echo 'address=/.lc/127.0.0.1' >> /usr/local/etc/dnsmasq.conf &&
echo 'port=53' >> /usr/local/etc/dnsmasq.conf &&
sudo mkdir -v /etc/resolver &&
sudo bash -c 'echo "nameserver 127.0.0.1" > /etc/resolver/lc' &&
sudo brew services start dnsmasq
```