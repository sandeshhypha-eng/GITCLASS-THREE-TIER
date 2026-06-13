Three-Tier Applications — README

Overview
This repository contains a three-tier example: a React frontend, an Express backend, and a MySQL database. It includes a Docker Compose setup for local development and non-Docker quickstarts for single-VM EC2 deployments.

```

Non-Docker EC2 quickstart (single VM)
This quickstart shows two common flows: Debian/Ubuntu (apt) and RPM-based (Amazon Linux, CentOS, RHEL) using `yum`/`dnf`.

1) System update and common tools (Ubuntu/Debian)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git nginx
```

1a) Install Node.js (Debian/Ubuntu)

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pm2
```

1b) RPM-based systems (Amazon Linux / CentOS / RHEL)

```bash
sudo yum update -y
sudo yum groupinstall -y "Development Tools"
sudo yum install -y curl git nginx
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -
sudo yum install -y nodejs
sudo npm install -g pm2
```

Database (MariaDB / MySQL)
- You can use MariaDB (mariadb-server) or MySQL Community Server. On RPM images `mariadb-server` is usually available; if not, enable the MySQL community repo.

RPM example (MySQL Community if mariadb-server not available):

```bash
sudo yum install -y https://repo.mysql.com/mysql80-community-release-el7-3.noarch.rpm
sudo yum install -y mysql-community-server
sudo systemctl enable --now mysqld
```

Reset MySQL temporary root password (MySQL Community Server)
When MySQL Community Server is installed it may generate a temporary root password logged to `/var/log/mysqld.log`. Reset it before running other SQL commands.

Find the temporary password:

```bash
sudo grep 'temporary password' /var/log/mysqld.log || sudo journalctl -u mysqld | grep 'temporary password' || true
# Example output: A temporary password is generated for root@localhost: s;gqqBW+.3jK
```

Reset interactively (recommended):

```bash
sudo mysql -u root -p'TEMP_PASSWORD_FROM_LOG' --connect-expired-password
```
Then at the `mysql>` prompt:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NEW_STRONG_PASSWORD';
CREATE DATABASE school;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'MyS3cure!Pass2026';
GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Or non-interactive (heredoc):

```bash
sudo mysql --connect-expired-password -u root -p'TEMP_PASSWORD_FROM_LOG' <<'SQL'
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NEW_STRONG_PASSWORD';
DELETE FROM mysql.user WHERE User='';
DROP DATABASE IF EXISTS test;
DELETE FROM mysql.db WHERE Db='test' OR Db LIKE 'test\_%';
FLUSH PRIVILEGES;

CREATE DATABASE school;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'MyS3cure!Pass2026';
GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
SQL
```

Common MySQL errors and fixes

- ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
	- Cause: `validate_password` enforces complexity/length.
	- Fix: choose a stronger password (example above). Or temporarily relax the plugin:

```sql
-- run as root inside mysql
SHOW VARIABLES LIKE 'validate_password%';
SET GLOBAL validate_password.length = 6;
SET GLOBAL validate_password.policy = LOW;
```

- ERROR 1410 (42000): You are not allowed to create a user with GRANT
	- Cause: `GRANT` failed because `CREATE USER` did not succeed (often due to password policy).
	- Fix: run `CREATE USER ... IDENTIFIED BY 'StrongPass'` first, then `GRANT ...`.

Create tables (as app user)

```bash
mysql -u appuser -p'MyS3cure!Pass2026' school -e "CREATE TABLE IF NOT EXISTS student (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40), roll_number INT, class VARCHAR(16)); CREATE TABLE IF NOT EXISTS teacher (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40), subject VARCHAR(40), class VARCHAR(16));"
```

Clone, build frontend and start backend (example)

```bash
git clone https://github.com/USERNAME/REPO.git
cd REPO/frontend
npm install && npm run build

cd ../backend
cat > .env <<EOF
host=localhost
user=appuser
password=MyS3cure!Pass2026
database=school
EOF

npm install
pm2 start server.js --name backend --env production
pm2 save
pm2 startup systemd
# Run the sudo command printed by `pm2 startup` to enable persistence
```

Verify and test

```bash
# Check backend logs
pm2 logs backend

# API check from the server
curl -sS http://127.0.0.1:3500/teacher

# From your laptop open:
# http://EC2_PUBLIC_IP
```

Optional Nginx proxy example

Place this in `/etc/nginx/sites-available/three-tier` and link to `sites-enabled` (adjust paths and hostnames as needed):

```nginx
server {
		listen 80;
		server_name _;

		root /var/www/three-tier; # optional if nginx serves static files

		location /api/ {
				proxy_pass http://127.0.0.1:3500/;
				proxy_set_header Host $host;
				proxy_set_header X-Real-IP $remote_addr;
				proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
				proxy_cache_bypass $http_upgrade;
		}

		location / {
				try_files $uri $uri/ =404;
		}
}
```

Then enable and reload nginx:

```bash
sudo ln -sf /etc/nginx/sites-available/three-tier /etc/nginx/sites-enabled/three-tier
sudo nginx -t
sudo systemctl restart nginx
```

Security notes
- Keep MySQL bound to `localhost` (do not open 3306 publicly).
- Do not commit `.env` files with secrets — use parameter store or a secrets manager in production.

Need help?
- I can add a `startup.sh` script, a sample `systemd` unit for the backend, or an `nginx.conf` file into the repo — tell me which you'd like and I'll add it.


Common MySQL errors (password policy / grant)

- ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
	- Cause: MySQL's `validate_password` plugin enforces complexity/length by default.
	- Fix (recommended): choose a stronger password (example: `MyS3cure!Pass2026`) when running
		`CREATE USER ... IDENTIFIED BY '...'`.
	- Alternative (temporary): relax the policy, create the user, then restore policy:
		```sql
		-- run as root inside mysql
		SHOW VARIABLES LIKE 'validate_password%';
		SET GLOBAL validate_password.length = 6;
		SET GLOBAL validate_password.policy = LOW;
		-- then create the user as shown above
		```

- ERROR 1410 (42000): You are not allowed to create a user with GRANT
	- Cause: `GRANT` failed because the `CREATE USER` step did not complete (often due to password policy).
	- Fix: run `CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'StrongPass!2026';` first, then run `GRANT ALL PRIVILEGES ...`.
# System update and tools (Amazon Linux / CentOS / RHEL)
sudo yum update -y

# Install development tools and common packages
sudo yum groupinstall -y "Development Tools"
sudo yum install -y curl git nginx mariadb-server

# Install Node.js (RPM NodeSource installer) and PM2
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -
sudo yum install -y nodejs
sudo npm install -g pm2

# Start MariaDB and secure it
sudo systemctl enable --now mariadb
sudo mysql_secure_installation || true

# Create database and app user (run in mysql prompt or via heredoc)
sudo mysql -u root -p <<SQL
CREATE DATABASE school;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'mysql123';
GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
SQL

# Create tables
mysql -u appuser -pmysql123 school -e "CREATE TABLE student (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40), roll_number INT, class VARCHAR(16)); CREATE TABLE teacher (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(40), subject VARCHAR(40), class VARCHAR(16));"

# Clone project and build frontend
git clone https://github.com/USERNAME/REPO.git
cd REPO/Docker-Compose-Projects/frontend
npm install && npm run build

# Configure and start backend
cd ../backend
cat > .env <<EOF
host=localhost
user=appuser
password=mysql123
database=school
EOF

npm install
pm2 start server.js --name backend --env production
pm2 save
pm2 startup systemd
# run the sudo command printed by pm2 startup to enable persistence

# Verify
pm2 logs backend
curl -sS http://127.0.0.1:3500/teacher

Visit http://EC2_PUBLIC_IP from your browser.

Notes
- The backend serves the React build from `frontend/build` when it exists — no separate Nginx is required. If you want Nginx in front, it can serve static files and proxy API requests to the backend.
- Keep MySQL bound to `localhost` and never expose 3306 to the public internet.
- If the web app still calls `http://backend:3500`, rebuild the frontend after setting `REACT_APP_API_BASE_URL=http://EC2_PUBLIC_IP:3500` in `frontend/.env`.

RPM / Amazon Linux MySQL notes (troubleshooting)

If your EC2 image is RPM-based (Amazon Linux, CentOS, RHEL) use `yum`/`dnf` package names and the RPM NodeSource installer. Common issues and commands:

- Detect OS (paste the output when asking for help):
	```bash
	cat /etc/os-release
	```

- Install MariaDB (recommended on Amazon Linux) / start service:
	```bash
	sudo yum install -y mariadb-server || sudo dnf install -y mariadb-server
	sudo systemctl enable --now mariadb
	```

- If `mariadb-server` is not available, try the MySQL Community RPM repo (example for EL7/CentOS):
	```bash
	sudo yum install -y https://repo.mysql.com/mysql80-community-release-el7-3.noarch.rpm
	sudo yum install -y mysql-community-server
	sudo systemctl enable --now mysqld
	```

- Find MySQL temporary root password (MySQL Community Server only):
	```bash
	sudo grep 'temporary password' /var/log/mysqld.log \
		|| sudo journalctl -u mysqld | grep 'temporary password' || true
	```
sudo mysql -u root -p's;gqqBW+.3jK' --connect-expired-password


- If `mysql_secure_installation` is missing, secure the server manually (run inside `sudo mysql`):
	```sql
	ALTER USER 'root'@'localhost' IDENTIFIED BY 'NEW_STRONG_PASSWORD';
	DELETE FROM mysql.user WHERE User='';
	DROP DATABASE IF EXISTS test;
	DELETE FROM mysql.db WHERE Db='test' OR Db LIKE 'test\_%';
	FLUSH PRIVILEGES;
	```

Reset MySQL temporary root password (exact commands)

When you install MySQL Community Server the installer may generate a temporary root password printed in `/var/log/mysqld.log`. You must reset that password before running other SQL statements.

1) Find the temporary password (example):

```bash
sudo grep 'temporary password' /var/log/mysqld.log || sudo journalctl -u mysqld | grep 'temporary password'
# Example output: "A temporary password is generated for root@localhost: s;gqqBW+.3jK"
```

2) Reset the password interactively (recommended):

```bash
sudo mysql -u root -p'TEMP_PASSWORD_FROM_LOG' --connect-expired-password
```
At the mysql> prompt run:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NEW_STRONG_PASSWORD';
-- then run any other secure commands, e.g. create app DB/user
CREATE DATABASE school;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'mysql123';
GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

3) Or run non-interactively from the shell (heredoc):

```bash
sudo mysql --connect-expired-password -u root -p'TEMP_PASSWORD_FROM_LOG' <<'SQL'
ALTER USER 'root'@'localhost' IDENTIFIED BY 'NEW_STRONG_PASSWORD';
DELETE FROM mysql.user WHERE User='';
DROP DATABASE IF EXISTS test;
DELETE FROM mysql.db WHERE Db='test' OR Db LIKE 'test\_%';
FLUSH PRIVILEGES;

CREATE DATABASE school;
CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'mysql123';
GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
FLUSH PRIVILEGES;
SQL
```

Notes and tips
- Do NOT type the SQL commands directly into the shell prompt — run them inside the MySQL client (or via heredoc as shown). The `ERROR 1820` indicates the server requires a password reset first.
- If your temporary password contains single quotes or special shell characters, wrap it in single quotes exactly as shown and avoid further shell interpolation.
- If `--connect-expired-password` is not accepted, omit it and just run `sudo mysql -u root -p` and enter the temporary password when prompted.

- Create the app database and user:
	```bash
	sudo mysql -u root -p <<SQL
	CREATE DATABASE school;
	CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'mysql123';
	GRANT ALL PRIVILEGES ON school.* TO 'appuser'@'localhost';
	FLUSH PRIVILEGES;
	SQL
	```

- Verify access as the app user:
	```bash
	mysql -u appuser -pmysql123 -e "SHOW DATABASES;"
	```

If any command fails, paste the `cat /etc/os-release` output and the exact error and I'll provide the tailored commands for your AMI.

Next steps
- Want automation? I can add a `startup.sh` and/or a `systemd` unit for the backend. Which do you prefer?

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



