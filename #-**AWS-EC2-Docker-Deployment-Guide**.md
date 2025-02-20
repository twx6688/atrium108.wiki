

This guide outlines the step-by-step process to set up **Node-RED, WordPress, and a Flask API** on an **AWS EC2 instance** using **Docker and NGINX Proxy Manager** with **Cloudflare DNS**.

---

## **Step 1: Install Docker & Docker Compose**
### **1.1 Update System & Install Docker**
```sh
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
```
📌 **Log out and log back in** to apply group changes.

### **1.2 Install Docker Compose**
```sh
sudo apt install -y docker-compose
```

---

## **Step 2: Install NGINX Proxy Manager (NPM) as a Reverse Proxy**
### **2.1 Create a Docker Network for NPM**
```sh
docker network create npm_network
```

### **2.2 Set Up NGINX Proxy Manager**
```sh
mkdir -p ~/nginx-proxy-manager && cd ~/nginx-proxy-manager
nano docker-compose.yml
```
Paste the following content:
```yaml
version: "3"
services:
  npm:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    environment:
      DB_SQLITE_FILE: "/data/database.sqlite"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    networks:
      - npm_network
networks:
  npm_network:
    external: true
```

### **2.3 Start NGINX Proxy Manager**
```sh
docker-compose up -d
```

### **2.4 Access NGINX Proxy Manager**
Go to **http://YOUR_EC2_PUBLIC_IP:81** and login with:
- **Email:** `admin@example.com`
- **Password:** `changeme`

Change your credentials immediately.

---

## **Step 3: Configure Proxy Hosts in NGINX Proxy Manager**

### **3.1 Add a Proxy Host for Node-RED**
1. Open NGINX Proxy Manager and go to **Proxy Hosts**.
2. Click **"Add Proxy Host"**.
3. Fill in:
   - **Domain Names:** `node-red.atrium108.com`
   - **Forward Hostname/IP:** `node-red`
   - **Forward Port:** `1880`
   - **Scheme:** `http`
4. Check **Block Common Exploits**.
5. Click **Save**.

### **3.2 Add a Proxy Host for WordPress**
Same steps as above but with:
- **Domain Names:** `demo.atrium108.com`
- **Forward Hostname/IP:** `wordpress`
- **Forward Port:** `80`
- **Scheme:** `http`

### **3.3 Add a Proxy Host for Flask API**
- **Domain Names:** `api.atrium108.com`
- **Forward Hostname/IP:** `localhost`
- **Forward Port:** `5000`
- **Scheme:** `http`

---

## **Step 4: Enable SSL Certificates in NGINX Proxy Manager**

1. Open NGINX Proxy Manager and edit each proxy host.
2. Go to **SSL tab** → Select **"Request a New SSL Certificate"**.
3. Check:
   - ✅ **Force SSL**
   - ✅ **HTTP/2 Support**
   - ✅ **HSTS Enabled**
   - ✅ **Agree to Let’s Encrypt Terms of Service**
4. Click **Save**.

Now test:
```
https://node-red.atrium108.com
https://demo.atrium108.com
https://api.atrium108.com
```

---

## **Step 5: Install and Run Node-RED, WordPress, and Flask API**

### **5.1 Install Node-RED**
```sh
mkdir -p ~/node-red && cd ~/node-red
nano docker-compose.yml
```
Paste:
```yaml
version: '3'
services:
  node-red:
    image: nodered/node-red:latest
    restart: unless-stopped
    networks:
      - npm_network
    ports:
      - "1880:1880"
    volumes:
      - ./data:/data
networks:
  npm_network:
    external: true
```
```sh
docker-compose up -d
```

### **5.2 Install WordPress**
```sh
mkdir -p ~/wordpress && cd ~/wordpress
nano docker-compose.yml
```
Paste:
```yaml
version: '3'
services:
  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpresspassword
    networks:
      - npm_network
  wordpress:
    image: wordpress:latest
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpresspassword
      WORDPRESS_DB_NAME: wordpress
    networks:
      - npm_network
networks:
  npm_network:
    external: true
```
```sh
docker-compose up -d
```

### **5.3 Install Flask API**
```sh
mkdir -p ~/flask-api && cd ~/flask-api
nano app.py
```
Paste:
```python
from flask import Flask
app = Flask(__name__)
@app.route("/")
def home():
    return "Flask API is running!"
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```
```sh
pip3 install flask
python3 app.py &
```

---

## **Final Steps: Test Services**
- **Node-RED:** `http://YOUR_EC2_PUBLIC_IP:1880`
- **WordPress:** `http://YOUR_EC2_PUBLIC_IP`
- **Flask API:** `http://YOUR_EC2_PUBLIC_IP:5000`

If needed, restart all services:
```sh
docker-compose down && docker-compose up -d
```

✅ **Deployment complete!** 🚀

