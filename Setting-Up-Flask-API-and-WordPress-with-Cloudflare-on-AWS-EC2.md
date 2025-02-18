# Setting Up Flask API and WordPress with Cloudflare on AWS EC2

## Step 1: Setup Your AWS EC2 Instance
We will first ensure your AWS EC2 instance is ready to run Docker and host both services.

### 1. Launch an EC2 Instance
- Go to the [[AWS EC2 Dashboard](https://console.aws.amazon.com/ec2)](https://console.aws.amazon.com/ec2).
- Click **Launch Instance**.
- Choose **Ubuntu 22.04 LTS** or **Debian 12** (since you prefer Debian).
- Select **t2.micro** (or higher if needed).
- Configure the following:
  - **Security Group**: Open ports **80 (HTTP), 443 (HTTPS), and 22 (SSH)**.
- Add a **key pair** to access the server.
- Click **Launch** and wait for the instance to be ready.

### 2. Connect to the EC2 Instance
Once the instance is running, connect via SSH from your terminal:
```sh
ssh -i /path/to/your-key.pem ubuntu@your-ec2-public-ip
```

### 3. Update and Install Necessary Packages
Run the following to update the system and install Docker:
```sh
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose
```

### 4. Enable and Start Docker
```sh
sudo systemctl enable docker
sudo systemctl start docker
```

At this point, your EC2 instance is ready with Docker installed.

Let me know once you're done, and we will proceed to the next step.