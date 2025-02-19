# Installing and Configuring Nginx on Ubuntu

## 1. Update Package Lists and Install Nginx
```bash
sudo apt update
sudo apt install -y nginx
```

## 2. Enable and Start Nginx
```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

## 3. Check Nginx Status
```bash
sudo systemctl status nginx
```

## 4. Allow Nginx Through Firewall (if UFW is enabled)
```bash
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status
```

## 5. Verify Installation
After installation, open a browser and enter your server's IP address:
```
http://your-server-ip
```
If Nginx is installed successfully, you will see the default Nginx welcome page.

---

## Troubleshooting

### 1. Check if Nginx is Running
```bash
sudo systemctl status nginx
```
If it's not running, start it with:
```bash
sudo systemctl start nginx
```

### 2. Check if Nginx is Listening on Port 80
```bash
sudo netstat -tulnp | grep nginx
```
or
```bash
sudo ss -tulnp | grep nginx
```

### 3. Check Firewall Rules
If you have `ufw` enabled, make sure Nginx is allowed:
```bash
sudo ufw allow 'Nginx Full'
sudo ufw reload
sudo ufw status
```

### 4. Check Nginx Configuration
Run:
```bash
sudo nginx -t
```
If there's an error, fix it before restarting.

### 5. Restart Nginx
```bash
sudo systemctl restart nginx
```

### 6. Check if Port 80 is Open
Run:
```bash
sudo netstat -tlnp | grep :80
```
or
```bash
sudo ss -tlnp | grep :80
```
If nothing is listening on port 80, check your Nginx config.

### 7. Test with `curl`
Try accessing your Nginx locally:
```bash
curl -I http://localhost
```
or from another machine:
```bash
curl -I http://your-server-ip
```

