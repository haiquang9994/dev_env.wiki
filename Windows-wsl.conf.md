# WSL

## Mount .ssh của windows

### Bước 1. Cấu hình WSL để giữ đúng quyền file của Windows (Bắt buộc)
```
sudo vim /etc/wsl.conf
```

```
[automount]
options = "metadata,umask=22,fmask=11"
```

```
wsl --shutdown
```

### Bước 2. Tạo liên kết Symbolic Link trong WSL
```
rm -rf ~/.ssh
```

```
ln -s /mnt/c/Users/YOUR_WINDOWS_USERNAME/.ssh ~/.ssh
```

### Bước 3. Sửa lại quyền (Permissions) cho thư mục .ssh trong WSL

```
# Đặt quyền 700 cho thư mục .ssh
chmod 700 ~/.ssh

# Đặt quyền 600 cho tất cả các file private key bên trong (id_rsa, id_ed25519...)
chmod 600 ~/.ssh/*

# Đặt quyền 644 cho các file public key (.pub) và file authorized_keys / known_hosts nếu có
chmod 644 ~/.ssh/*.pub
chmod 644 ~/.ssh/known_hosts 2>/dev/null
```

### Bước 4: Kiểm tra kết quả
```
ls -la ~/.ssh
```

---

## Nội dung cũ của page này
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

