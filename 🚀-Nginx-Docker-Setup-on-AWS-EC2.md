# 🚀 Nginx Docker Setup on AWS EC2

This document provides a step-by-step guide to setting up an **Nginx Docker container** on AWS EC2, including configuration and troubleshooting steps.

---

## 📌 Prerequisites
- An **AWS EC2 instance** (Ubuntu/Debian/AMZ Linux).
- **Docker** installed.
- **Port 8080** open in AWS Security Groups.

---

## 🏗️ Step 1: Install Docker (If Not Installed)
SSH into your EC2 instance and install Docker:

```bash
sudo apt update -y      # Ubuntu/Debian
sudo apt install docker.io -y
```

For Amazon Linux:
```bash
sudo yum update -y
sudo yum install docker -y
```

Start and enable Docker:
```bash
sudo systemctl start docker
sudo systemctl enable docker
```

---

## 🏗️ Step 2: Run Nginx in Docker
Run an **Nginx container** and expose port **8080**:

```bash
docker run -d --name nginx_container -p 8080:80 nginx:latest
```

Verify the container is running:
```bash
docker ps
```

---

## 🛠️ Step 3: Configure AWS Security Group
1. Go to **AWS Console** → **EC2** → **Security Groups**.
2. Edit **Inbound Rules** and **add a new rule**:
   - **Type:** Custom TCP
   - **Port Range:** `8080`
   - **Source:** `0.0.0.0/0` (or your IP for security)

Now, you can access **Nginx from your browser**:
```http
http://YOUR_PUBLIC_IP:8080/
```

---

## ⚙️ Step 4: Custom Nginx Configuration
Create a directory for custom Nginx files:
```bash
mkdir -p ~/nginx-docker/html ~/nginx-docker/conf.d
```

Create an `index.html` page:
```bash
echo '<h1>Hello from Nginx in Docker!</h1>' > ~/nginx-docker/html/index.html
```

Create a custom **Nginx configuration file** (`conf.d/default.conf`):
```nginx
server {
    listen 80;
    server_name _;
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

Restart the container with volumes:
```bash
docker stop nginx_container

docker run -d --name nginx_container \
  -p 8080:80 \
  -v ~/nginx-docker/html:/usr/share/nginx/html \
  -v ~/nginx-docker/conf.d:/etc/nginx/conf.d \
  nginx:latest
```

---

## 🔧 Troubleshooting

### ❌ "Site Can't Be Reached" on Port 8080
1. **Verify the container is running:**
   ```bash
   docker ps
   ```
2. **Check if Nginx is listening:**
   ```bash
   docker exec -it nginx_container netstat -tulnp | grep 80
   ```
3. **Check AWS Security Group** (ensure port 8080 is open).
4. **Test inside EC2 instance:**
   ```bash
   curl -I http://localhost:8080
   ```

---

### ❌ "Connection Refused" Error
1. **Check Docker logs:**
   ```bash
   docker logs nginx_container
   ```
2. **Restart the container:**
   ```bash
   docker restart nginx_container
   ```
3. **Ensure firewall allows traffic:**
   ```bash
   sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
   ```

---

## 🎯 Final Testing
After setup, access your server in a browser:

```http
http://YOUR_PUBLIC_IP:8080/
```

If you see **"Hello from Nginx in Docker!"**, the setup is successful! 🎉

---

## 🎯 Optional: Secure with Cloudflare SSL
Since you're using **Cloudflare for SSL**, follow these steps:
1. **Point your domain to your EC2 IP** in Cloudflare.
2. Go to **SSL/TLS settings** and choose **"Full"** mode.
3. Ensure traffic routes through **Cloudflare (orange cloud enabled ☁️).**

---

## 🚀 Wrapping Up
✅ Nginx is running in Docker.
✅ EC2 Security Group allows port 8080.
✅ Custom configurations are set up.
✅ Basic troubleshooting covered.

Let me know if you need further customization! 🚀

