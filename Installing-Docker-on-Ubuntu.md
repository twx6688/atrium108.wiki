## Step 1: Update the Package List
```bash
sudo apt update
sudo apt upgrade -y
```

## Step 2: Install Required Dependencies
```bash
sudo apt install -y ca-certificates curl gnupg
```

## Step 3: Add Docker’s Official GPG Key
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## Step 4: Set Up the Docker Repository
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## Step 5: Update Package List Again
```bash
sudo apt update
```

## Step 6: Install Docker Engine, CLI, and Containerd
```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Step 7: Verify Docker Installation
```bash
sudo docker --version
sudo systemctl status docker
```

## Step 8: Enable Docker to Start on Boot
```bash
sudo systemctl enable docker
```

## Step 9: Add Your User to the Docker Group (Optional)
By default, Docker requires root privileges. To run Docker as a non-root user, add yourself to the `docker` group:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

## Step 10: Test Docker Installation
```bash
docker run hello-world
```

This should download and run the `hello-world` container, confirming that Docker is installed correctly.

