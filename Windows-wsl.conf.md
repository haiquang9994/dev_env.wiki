```
[automount]
enabled = true
options = "metadata,uid=1000,gid=1000,umask=22,fmask=11"
```

```
echo '[automount]
enabled = true
options = "metadata,uid=1000,gid=1000,umask=22,fmask=11"' | sudo tee /etc/wsl.conf
```