(Non-Docker) Deploy the Three-Tier App to EC2 (Step-by-step)

This section describes how to deploy the project to a single AWS EC2 instance without using Docker. It installs Node.js, MySQL, Nginx and runs the backend with PM2 while serving the built React frontend with Nginx.

Prerequisites
- An AWS account and an SSH key pair.
- Security group allowing SSH (22) from your IP and HTTP (80) from 0.0.0.0/0. Optionally allow 3500 only from your IP for testing.

1) Launch and SSH into EC2

	# Example (replace with your key and IP)
	ssh -i ~/path/to/key.pem ubuntu@EC2_PUBLIC_IP

2) Update and install core packages

	sudo apt update && sudo apt upgrade -y
	sudo apt install -y build-essential curl git nginx mysql-server

3) Install Node.js LTS and PM2

	curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
	sudo apt install -y nodejs
	sudo npm install -g pm2

4) Configure MySQL and create DB/user

	sudo mysql_secure_installation
	sudo mysql -u root -p
	# in mysql shell:
	CREATE DATABASE school;
	CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'mysql123';
	GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
	FLUSH PRIVILEGES;
	EXIT;

	# Create tables
	mysql -u appuser -pmysql123 school -e "CREATE TABLE student (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40), roll_number INT, class VARCHAR(16)); CREATE TABLE teacher (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40), subject VARCHAR(40), class VARCHAR(16));"

5) Copy or clone the project

	# using git
	git clone https://github.com/USERNAME/REPO.git
	cd REPO/Docker-Compose-Projects

6) Backend setup and run

	cd backend
	# create .env matching server.js keys
	cat > .env <<EOF
host=localhost
user=appuser
password=mysql123
database=school
EOF

	npm install
	# test run
	node server.js

	# run with pm2 for production
	pm2 start server.js --name backend
	pm2 save
	pm2 startup systemd
	# run the command printed by pm2 startup with sudo

7) Frontend build and serve with Nginx

	cd ../frontend
	npm install
	# set API URL used by browser (optional, we'll proxy with nginx below)
	# edit frontend/.env: REACT_APP_API_BASE_URL=http://EC2_PUBLIC_IP:3500
	npm run build

	sudo rm -rf /var/www/three-tier
	sudo mkdir -p /var/www/three-tier
	sudo cp -r build/* /var/www/three-tier/

8) Configure Nginx to serve the frontend and proxy API

	sudo tee /etc/nginx/sites-available/three-tier > /dev/null <<'NGINX'
server {
		listen 80;
		server_name _;

		root /var/www/three-tier;
		index index.html;

		location / {
				try_files $uri /index.html;
		}

		location /addteacher {
				proxy_pass http://127.0.0.1:3500/addteacher;
				proxy_http_version 1.1;
				proxy_set_header Upgrade $http_upgrade;
				proxy_set_header Connection 'upgrade';
				proxy_set_header Host $host;
				proxy_cache_bypass $http_upgrade;
		}

		location /teacher {
				proxy_pass http://127.0.0.1:3500/teacher;
				proxy_set_header Host $host;
		}
}
NGINX

	sudo ln -sf /etc/nginx/sites-available/three-tier /etc/nginx/sites-enabled/three-tier
	sudo nginx -t
	sudo systemctl restart nginx

9) Verify and test

	# Backend logs
	pm2 logs backend

	# API test from the server
	curl -sS http://127.0.0.1:3500/teacher

	# From your laptop open in browser:
	http://EC2_PUBLIC_IP

10) Auto-start and systemd (optional)

	# PM2 already generates a startup script for the node process. If you prefer systemd units for nginx or other services, create them under /etc/systemd/system and enable.

Security notes
- Keep MySQL bound to localhost (do not open 3306 publicly).
- Do not commit `.env` files with secrets — use parameter store or secrets manager for production.

Need help?
- I can add a sample `systemd` unit for the backend or a ready `nginx.conf` file in the repo. Tell me what you prefer.

---

Quick non-Docker quickstart (serve frontend from backend)

Follow these exact commands on the EC2 instance after you have cloned or copied the repository. This uses the backend to serve the built React app (no Nginx required) and runs the backend with PM2.

1) Build the frontend

```bash
cd ~/Three-Tier-Applications/frontend
npm install
npm run build
```

2) Configure and start the backend

```bash
cd ../backend
# create .env with local DB credentials (example)
cat > .env <<EOF
host=localhost
user=appuser
password=mysql123
database=school
EOF

npm install
# Start backend with PM2 (production)
pm2 start server.js --name backend --env production
pm2 save
pm2 startup systemd
# follow the printed command from pm2 startup to enable the service
```

3) Test locally on the EC2 instance

```bash
# API check
curl -sS http://127.0.0.1:3500/teacher

# From your laptop open:
# http://EC2_PUBLIC_IP
```



