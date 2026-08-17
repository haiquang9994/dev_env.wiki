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


## WSL dùng ssh-agent của windows powershell

### Bước 1: Cài đặt các công cụ cần thiết

#### Trên Windows (Cài npiperelay):Mở PowerShell (với quyền Admin)

```
winget install -e --id albertony.npiperelay
```

#### Trên WSL (Cài socat)

```
sudo apt update && sudo apt install -y socat
```

### Bước 2: Cấu hình WSL tự động kết nối sang Windows Agent

```
vim ~/.bashrc
```

```
# Đường dẫn tạo Socket giả lập cho SSH trong WSL
export SSH_AUTH_SOCK=$HOME/.ssh/agent.sock

# Kiểm tra nếu chưa có kết nối thì tự động chạy nền npiperelay để kết nối sang Windows
if ! ss -elx | grep -q "$SSH_AUTH_SOCK"; then
    # Xóa file socket rác nếu có từ phiên làm việc trước
    rm -f "$SSH_AUTH_SOCK"
    
    # Chạy ngầm socat để làm cầu nối sang dịch vụ OpenSSH của Windows
    (setsid socat UNIX-LISTEN:"$SSH_AUTH_SOCK",fork EXEC:"npiperelay.exe -ei -s //./pipe/openssh-ssh-agent",nofork &) >/dev/null 2>&1
fi
```

### Bước 3: Áp dụng cấu hình và kiểm tra

#### Đóng toàn bộ terminal WSL cũ đi và mở lại một cửa sổ WSL mới để script kích hoạt.
#### Kiểm tra danh sách key đang được "chia sẻ" từ Windows sang bằng lệnh
```
ssh-add -l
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

