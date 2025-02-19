# WordPress Installation in Docker on AWS EC2

## Prerequisites
- **AWS EC2 instance** (Ubuntu/Debian recommended)
- **Docker & Docker Compose installed**
- **Security Group configured to allow HTTP (80), HTTPS (443), and SSH (22) access**

## Step 1: Install Docker & Docker Compose

```sh
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io
sudo systemctl enable --now docker

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

Verify installation:
```sh
docker --version
docker-compose --version
```

---

## Step 2: Create Docker Compose File

Create a directory for WordPress:
```sh
mkdir -p ~/wordpress && cd ~/wordpress
```

Create the `docker-compose.yml` file:
```sh
nano docker-compose.yml
```

Paste the following content:
```yaml
version: '3.9'

services:
  mysql:
    image: mysql:8.0
    container_name: wordpress_mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: "your_secure_password"
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: "your_secure_password"
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - wp_network

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: unless-stopped
    depends_on:
      - mysql
    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: "your_secure_password"
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - ./wordpress:/var/www/html
    networks:
      - wp_network
    ports:
      - "8080:80"

networks:
  wp_network:

volumes:
  mysql_data:
  wp_data:
```

---

## Step 3: Deploy WordPress

Run the following command to start WordPress and MySQL:
```sh
docker-compose up -d
```

Check running containers:
```sh
docker ps
```

---

## Step 4: Configure AWS Security Group

### Open Required Ports
1. Go to **AWS Console** → **EC2 Dashboard**
2. Select your **EC2 instance**
3. Navigate to **Security Group**
4. Add inbound rules:
   - **SSH (22)** → Allow from **your IP**
   - **HTTP (80)** → Allow from **0.0.0.0/0**
   - **HTTPS (443)** → Allow from **0.0.0.0/0**
   - **Custom TCP (8080)** → Allow from **0.0.0.0/0**
5. Save the changes

Verify port accessibility:
```sh
nc -zv your-ec2-public-ip 8080
```

---

## Step 5: Access WordPress

- Open a browser and go to:
  ```
  http://your-ec2-public-ip:8080
  ```
- Complete the WordPress setup

---

## Step 6: Secure with Cloudflare (Optional)
1. Point your **domain to EC2** in Cloudflare DNS
2. Enable **Full (Strict) SSL** in Cloudflare
3. Redirect all traffic to HTTPS in **Page Rules**

---

## Step 7: Manage Containers

### Restart WordPress
```sh
docker-compose restart wordpress
```

### Stop Containers
```sh
docker-compose down
```

### Update WordPress
```sh
docker pull wordpress:latest && docker-compose up -d
```

---

## Conclusion
You have successfully installed **WordPress in Docker on AWS EC2**. Now, you can start customizing your WordPress site!

🚀 Let me know if you need further assistance!

