# Apache Virtual Host Hosting — 5 Static + 5 Dynamic Applications

A reproducible, production-oriented reference for hosting **10 applications on one AWS EC2 instance** using Apache HTTP Server:

- **5 static applications**: HTML/CSS/JavaScript
- **5 dynamic applications**: PHP + Apache + MySQL/MariaDB-compatible database client
- **Domain-based virtual hosting**
- **Port-based virtual hosting**
- AWS CLI based EC2 creation
- Public access plus AWS Systems Manager (SSM) access
- Apache `sites-available` / `sites-enabled` layout
- Symlink-based activation
- Validation, permissions, logging, and troubleshooting
- Designed so the same pattern can be replicated in another environment

> **Important:** This guide uses example domain names. Replace them with domains that you own/control.

---

## 1. Target Architecture

### 1.1 Applications

| App | Type | Domain | Port-based URL | Document Root |
|---|---|---|---:|---|
| static1 | Static | `static1.example.com` | `8081` | `/var/www/apps/static1/public` |
| static2 | Static | `static2.example.com` | `8082` | `/var/www/apps/static2/public` |
| static3 | Static | `static3.example.com` | `8083` | `/var/www/apps/static3/public` |
| static4 | Static | `static4.example.com` | `8084` | `/var/www/apps/static4/public` |
| static5 | Static | `static5.example.com` | `8085` | `/var/www/apps/static5/public` |
| dynamic1 | PHP | `dynamic1.example.com` | `8091` | `/var/www/apps/dynamic1/public` |
| dynamic2 | PHP | `dynamic2.example.com` | `8092` | `/var/www/apps/dynamic2/public` |
| dynamic3 | PHP | `dynamic3.example.com` | `8093` | `/var/www/apps/dynamic3/public` |
| dynamic4 | PHP | `dynamic4.example.com` | `8094` | `/var/www/apps/dynamic4/public` |
| dynamic5 | PHP | `dynamic5.example.com` | `8095` | `/var/www/apps/dynamic5/public` |

The domain-based configuration uses normal HTTP port **80**. The port-based configuration uses dedicated application ports.

---

# 2. AWS Prerequisites

You need:

- AWS CLI configured
- An AWS Region
- A VPC and subnet
- A security group
- An EC2-compatible Linux AMI
- An IAM instance profile containing `AmazonSSMManagedInstanceCore`
- DNS records for the domains if using real domains

Recommended approach:

```text
Internet
   |
   +---- DNS ----> EC2 public IP / Elastic IP
   |
   +---- HTTP/HTTPS :80/:443
   |
AWS EC2
   |
   +---- Apache
   |      |
   |      +---- static1 ... static5
   |      |
   |      +---- dynamic1 ... dynamic5
   |
   +---- SSM Agent
```

For administration, prefer **SSM Session Manager** instead of exposing SSH port 22.

---

# 3. AWS CLI — Create EC2 for Public + SSM Access

## 3.1 Set variables

Run these from a workstation where AWS CLI is configured:

```bash
export AWS_REGION="ap-south-1"
export KEY_NAME="my-key"
export VPC_ID="vpc-xxxxxxxx"
export SUBNET_ID="subnet-xxxxxxxx"
export INSTANCE_PROFILE="EC2-SSM-Role"
export INSTANCE_NAME="apache-vhost-server"
```

Check the AWS identity:

```bash
aws sts get-caller-identity
```

Check the region:

```bash
aws configure get region
```

---

## 3.2 Find an Ubuntu AMI

Example:

```bash
aws ec2 describe-images \
  --region "$AWS_REGION" \
  --owners 099720109477 \
  --filters \
    "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
    "Name=state,Values=available" \
  --query 'Images | sort_by(@,&CreationDate)[-1].[ImageId,Name]' \
  --output table
```

Store the returned AMI ID:

```bash
export AMI_ID="ami-xxxxxxxx"
```

> AMI IDs are region-specific. Do not copy an AMI ID from another region without checking it.

---

# 4. Security Group

Create the security group:

```bash
export SG_ID=$(aws ec2 create-security-group \
  --region "$AWS_REGION" \
  --group-name apache-vhost-sg \
  --description "Security group for Apache virtual host server" \
  --vpc-id "$VPC_ID" \
  --query 'GroupId' \
  --output text)

echo "$SG_ID"
```

Allow HTTP:

```bash
aws ec2 authorize-security-group-ingress \
  --region "$AWS_REGION" \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

Allow HTTPS:

```bash
aws ec2 authorize-security-group-ingress \
  --region "$AWS_REGION" \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

### Port-based testing

If the application ports must be directly reachable from the Internet, allow only the required ports:

```bash
for PORT in 8081 8082 8083 8084 8085 8091 8092 8093 8094 8095
do
  aws ec2 authorize-security-group-ingress \
    --region "$AWS_REGION" \
    --group-id "$SG_ID" \
    --protocol tcp \
    --port "$PORT" \
    --cidr 0.0.0.0/0
done
```

**Best practice:** For production, avoid exposing many application ports publicly. Prefer:

```text
Internet -> 80/443 -> Reverse Proxy / Load Balancer -> Application
```

Use direct application ports mainly for testing, internal services, or controlled environments.

---

# 5. Launch EC2

Launch the instance:

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --region "$AWS_REGION" \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --subnet-id "$SUBNET_ID" \
  --security-group-ids "$SG_ID" \
  --iam-instance-profile Name="$INSTANCE_PROFILE" \
  --associate-public-ip-address \
  --tag-specifications \
  'ResourceType=instance,Tags=[{Key=Name,Value=apache-vhost-server}]' \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "$INSTANCE_ID"
```

Wait for the instance:

```bash
aws ec2 wait instance-running \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID"
```

Get the public IP:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text
```

---

# 6. Connect Using AWS Systems Manager

Check that the instance is registered with SSM:

```bash
aws ssm describe-instance-information \
  --region "$AWS_REGION"
```

Start a Session Manager shell:

```bash
aws ssm start-session \
  --region "$AWS_REGION" \
  --target "$INSTANCE_ID"
```

Inside the EC2 instance:

```bash
whoami
hostname
uname -a
```

### Why SSM?

SSM avoids the need to expose SSH port 22.

The recommended administration model is:

```text
Administrator
      |
      v
AWS Systems Manager
      |
      v
EC2
```

rather than:

```text
Administrator
      |
      v
Internet :22
      |
      v
EC2
```

---

# 7. Update the Linux Server

Inside EC2:

```bash
sudo apt update
sudo apt upgrade -y
```

Check OS:

```bash
cat /etc/os-release
```

Check CPU:

```bash
nproc
```

Check memory:

```bash
free -h
```

Check disk:

```bash
df -h
```

---

# 8. Install Apache

Install Apache:

```bash
sudo apt install -y apache2
```

Enable Apache at boot:

```bash
sudo systemctl enable apache2
```

Start Apache:

```bash
sudo systemctl start apache2
```

Check version:

```bash
apache2 -v
```

Check service:

```bash
sudo systemctl status apache2
```

Check active state:

```bash
systemctl is-active apache2
```

---

# 9. Install PHP for Dynamic Applications

Install PHP and Apache integration:

```bash
sudo apt update
sudo apt install -y php libapache2-mod-php php-mysql
```

Check PHP:

```bash
php --version
```

Check Apache PHP module:

```bash
apache2ctl -M | grep php
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# 10. Database Client / MySQL

If the dynamic applications require a MySQL-compatible database:

```bash
sudo apt install -y mysql-client
```

Check:

```bash
mysql --version
```

If the database itself is required on this EC2 instance:

```bash
sudo apt install -y mysql-server
```

Check:

```bash
systemctl is-active mysql
```

> **Best practice:** For production, consider Amazon RDS instead of running the database on the same web server.

---

# 11. Recommended Application Directory Structure

Do not put all applications directly under one shared directory.

Create:

```text
/var/www/apps/
├── static1/
│   └── public/
├── static2/
│   └── public/
├── static3/
│   └── public/
├── static4/
│   └── public/
├── static5/
│   └── public/
├── dynamic1/
│   └── public/
├── dynamic2/
│   └── public/
├── dynamic3/
│   └── public/
├── dynamic4/
│   └── public/
└── dynamic5/
    └── public/
```

Create the directories:

```bash
sudo mkdir -p /var/www/apps/{static1,static2,static3,static4,static5,dynamic1,dynamic2,dynamic3,dynamic4,dynamic5}/public
```

Set ownership:

```bash
sudo chown -R www-data:www-data /var/www/apps
```

Set directory permissions:

```bash
sudo find /var/www/apps -type d -exec chmod 755 {} \;
```

Set file permissions:

```bash
sudo find /var/www/apps -type f -exec chmod 644 {} \;
```

---

# 12. Deploy Static Applications

Example for `static1`:

```bash
cd /var/www/apps/static1/public
```

Create a test page:

```bash
sudo tee index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>Static 1</title>
</head>
<body>
    <h1>Static Application 1</h1>
</body>
</html>
EOF
```

If the application is supplied as a ZIP:

```bash
cd /var/www/apps/static1/public
sudo wget "https://example.com/static1.zip" -O static1.zip
sudo unzip static1.zip
```

Install unzip if necessary:

```bash
sudo apt install -y unzip
```

Repeat the same pattern for static2 through static5.

---

# 13. Deploy Dynamic PHP Applications

Example:

```bash
cd /var/www/apps/dynamic1/public
```

Create a test PHP page:

```bash
sudo tee index.php > /dev/null <<'EOF'
<?php
echo "<h1>Dynamic Application 1</h1>";
echo "<p>PHP is working.</p>";
?>
EOF
```

Test PHP from the command line:

```bash
php index.php
```

Repeat for dynamic2 through dynamic5.

For a real application, deploy the application's files into its own `public` directory and keep configuration/secrets outside the web root whenever possible.

---

# 14. Important: Do Not Keep Unwanted Default Files

The default Apache document root is:

```text
/var/www/html
```

The default page may contain:

```text
/var/www/html/index.html
```

Do not delete files blindly. First inspect:

```bash
ls -la /var/www/html
```

If the default site is no longer needed:

```bash
sudo a2dissite 000-default.conf
```

Then reload:

```bash
sudo systemctl reload apache2
```

For a dedicated virtual-host server, this is cleaner than leaving the default site active.

---

# 15. Apache Configuration Layout

Go to:

```bash
cd /etc/apache2
```

Important files and directories:

| Item | Type | Purpose |
|---|---|---|
| `apache2.conf` | File | Main Apache configuration |
| `ports.conf` | File | Ports Apache listens on |
| `envvars` | File | Apache environment variables |
| `magic` | File | File/MIME detection rules |
| `sites-available/` | Directory | Available virtual host configurations |
| `sites-enabled/` | Directory | Enabled virtual hosts |
| `mods-available/` | Directory | Available Apache modules |
| `mods-enabled/` | Directory | Enabled Apache modules |
| `conf-available/` | Directory | Available global configuration snippets |
| `conf-enabled/` | Directory | Enabled global configuration snippets |

Apache's main configuration includes the enabled configuration directories.

---

# 16. Available vs Enabled

Apache uses an important pattern:

```text
*-available
      |
      | symlink / activation
      v
*-enabled
```

Example:

```text
sites-available/stuffy.conf
             |
             | symlink
             v
sites-enabled/stuffy.conf
```

The configuration file is stored in `sites-available`.

The enabled site is represented by a symlink in `sites-enabled`.

### Enable/disable commands

| Task | Enable | Disable |
|---|---|---|
| Site | `a2ensite name.conf` | `a2dissite name.conf` |
| Module | `a2enmod name` | `a2dismod name` |
| Config | `a2enconf name` | `a2disconf name` |

---

# 17. Manual Symlink Method

If you specifically want to create the symlink manually:

```bash
sudo ln -s \
  /etc/apache2/sites-available/stuffy.conf \
  /etc/apache2/sites-enabled/stuffy.conf
```

Verify:

```bash
ls -l /etc/apache2/sites-enabled/
```

You should see something similar to:

```text
stuffy.conf -> ../sites-available/stuffy.conf
```

### Recommended operational method

For normal Apache administration, prefer:

```bash
sudo a2ensite stuffy.conf
```

because Apache provides the helper specifically for managing site activation.

Use manual `ln -s` when you are learning or when a controlled automation process explicitly requires it.

---

# 18. Default Apache Sites

`000-default.conf` is the default HTTP virtual host.

Typical behavior:

```text
Port 80
   |
   v
/var/www/html
```

`default-ssl.conf` is the default HTTPS configuration template.

Typical HTTPS behavior:

```text
Port 443
   |
   v
TLS/SSL
   |
   v
Virtual Host
```

HTTPS requires a valid certificate and private key.

For production, use a real certificate, commonly via an ACME client such as Certbot/Let's Encrypt, or use AWS Certificate Manager when TLS terminates at an AWS load balancer.

---

# 19. Create Domain-Based Static Virtual Hosts

## 19.1 Static 1

Create:

```bash
sudo nano /etc/apache2/sites-available/static1.example.com.conf
```

Configuration:

```apache
<VirtualHost *:80>
    ServerName static1.example.com
    DocumentRoot /var/www/apps/static1/public

    <Directory /var/www/apps/static1/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.html

    ErrorLog ${APACHE_LOG_DIR}/static1-error.log
    CustomLog ${APACHE_LOG_DIR}/static1-access.log combined
</VirtualHost>
```

Enable:

```bash
sudo a2ensite static1.example.com.conf
```

---

# 20. Static Virtual Hosts 2–5

Use the same pattern.

### Static 2

```apache
<VirtualHost *:80>
    ServerName static2.example.com
    DocumentRoot /var/www/apps/static2/public

    <Directory /var/www/apps/static2/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.html

    ErrorLog ${APACHE_LOG_DIR}/static2-error.log
    CustomLog ${APACHE_LOG_DIR}/static2-access.log combined
</VirtualHost>
```

### Static 3

```apache
<VirtualHost *:80>
    ServerName static3.example.com
    DocumentRoot /var/www/apps/static3/public

    <Directory /var/www/apps/static3/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.html

    ErrorLog ${APACHE_LOG_DIR}/static3-error.log
    CustomLog ${APACHE_LOG_DIR}/static3-access.log combined
</VirtualHost>
```

### Static 4

```apache
<VirtualHost *:80>
    ServerName static4.example.com
    DocumentRoot /var/www/apps/static4/public

    <Directory /var/www/apps/static4/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.html

    ErrorLog ${APACHE_LOG_DIR}/static4-error.log
    CustomLog ${APACHE_LOG_DIR}/static4-access.log combined
</VirtualHost>
```

### Static 5

```apache
<VirtualHost *:80>
    ServerName static5.example.com
    DocumentRoot /var/www/apps/static5/public

    <Directory /var/www/apps/static5/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.html

    ErrorLog ${APACHE_LOG_DIR}/static5-error.log
    CustomLog ${APACHE_LOG_DIR}/static5-access.log combined
</VirtualHost>
```

Enable all five:

```bash
for SITE in static1.example.com static2.example.com static3.example.com static4.example.com static5.example.com
do
    sudo a2ensite "$SITE.conf"
done
```

---

# 21. Create Domain-Based Dynamic PHP Virtual Hosts

Dynamic applications use the same virtual-host structure but serve PHP files.

Example:

```bash
sudo nano /etc/apache2/sites-available/dynamic1.example.com.conf
```

Configuration:

```apache
<VirtualHost *:80>
    ServerName dynamic1.example.com
    DocumentRoot /var/www/apps/dynamic1/public

    <Directory /var/www/apps/dynamic1/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.php index.html

    ErrorLog ${APACHE_LOG_DIR}/dynamic1-error.log
    CustomLog ${APACHE_LOG_DIR}/dynamic1-access.log combined
</VirtualHost>
```

Repeat for dynamic2–dynamic5, changing:

```text
ServerName
DocumentRoot
log filenames
```

Enable:

```bash
for SITE in dynamic1.example.com dynamic2.example.com dynamic3.example.com dynamic4.example.com dynamic5.example.com
do
    sudo a2ensite "$SITE.conf"
done
```

---

# 22. Verify All Enabled Virtual Hosts

Run:

```bash
sudo apache2ctl -S
```

This is one of the most useful Apache troubleshooting commands.

It shows:

- Virtual hosts
- IP:port bindings
- Server names
- Which configuration file defines each virtual host
- Default virtual host for a listener

Also run:

```bash
sudo apache2ctl configtest
```

Expected:

```text
Syntax OK
```

Only after a successful configuration test:

```bash
sudo systemctl reload apache2
```

Check:

```bash
sudo systemctl status apache2
```

---

# 23. DNS Configuration for Domain-Based Hosting

For each domain, create an A record pointing to the EC2 public IP or, preferably, an Elastic IP.

Example:

```text
static1.example.com   A   <EC2-IP>
static2.example.com   A   <EC2-IP>
static3.example.com   A   <EC2-IP>
static4.example.com   A   <EC2-IP>
static5.example.com   A   <EC2-IP>

dynamic1.example.com  A   <EC2-IP>
dynamic2.example.com  A   <EC2-IP>
dynamic3.example.com  A   <EC2-IP>
dynamic4.example.com  A   <EC2-IP>
dynamic5.example.com  A   <EC2-IP>
```

Check DNS:

```bash
dig +short static1.example.com
```

Or:

```bash
nslookup static1.example.com
```

---

# 24. How Domain-Based Virtual Hosting Works

Suppose the browser requests:

```text
http://static1.example.com
```

The request contains:

```text
Host: static1.example.com
```

Apache receives the request on port 80 and selects the virtual host whose `ServerName` matches the Host header.

Conceptually:

```text
Client
  |
  | http://static1.example.com
  v
DNS
  |
  v
EC2 :80
  |
  v
Apache
  |
  +-- Host: static1.example.com
  |
  v
static1.example.com.conf
  |
  v
/var/www/apps/static1/public
```

This allows many websites to share one IP address and one Apache server.

---

# 25. Port-Based Virtual Hosting

Port-based hosting identifies the application using the destination port.

Example:

```text
EC2:8081 -> static1
EC2:8082 -> static2
EC2:8083 -> static3
EC2:8084 -> static4
EC2:8085 -> static5

EC2:8091 -> dynamic1
EC2:8092 -> dynamic2
EC2:8093 -> dynamic3
EC2:8094 -> dynamic4
EC2:8095 -> dynamic5
```

---

# 26. Configure Apache Listening Ports

Edit:

```bash
sudo nano /etc/apache2/ports.conf
```

Keep the normal port:

```apache
Listen 80
```

Add:

```apache
Listen 8081
Listen 8082
Listen 8083
Listen 8084
Listen 8085

Listen 8091
Listen 8092
Listen 8093
Listen 8094
Listen 8095
```

Check the resulting configuration:

```bash
cat /etc/apache2/ports.conf
```

---

# 27. Port-Based Static Virtual Host

Create:

```bash
sudo nano /etc/apache2/sites-available/static1-port.conf
```

Use:

```apache
<VirtualHost *:8081>
    ServerName static1.example.com
    DocumentRoot /var/www/apps/static1/public

    <Directory /var/www/apps/static1/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.html

    ErrorLog ${APACHE_LOG_DIR}/static1-port-error.log
    CustomLog ${APACHE_LOG_DIR}/static1-port-access.log combined
</VirtualHost>
```

Repeat for 8082–8085.

Example:

```apache
<VirtualHost *:8082>
    ServerName static2.example.com
    DocumentRoot /var/www/apps/static2/public
    <Directory /var/www/apps/static2/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>
    DirectoryIndex index.html
    ErrorLog ${APACHE_LOG_DIR}/static2-port-error.log
    CustomLog ${APACHE_LOG_DIR}/static2-port-access.log combined
</VirtualHost>
```

---

# 28. Port-Based Dynamic Virtual Host

Example:

```bash
sudo nano /etc/apache2/sites-available/dynamic1-port.conf
```

Configuration:

```apache
<VirtualHost *:8091>
    ServerName dynamic1.example.com
    DocumentRoot /var/www/apps/dynamic1/public

    <Directory /var/www/apps/dynamic1/public>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    DirectoryIndex index.php index.html

    ErrorLog ${APACHE_LOG_DIR}/dynamic1-port-error.log
    CustomLog ${APACHE_LOG_DIR}/dynamic1-port-access.log combined
</VirtualHost>
```

Repeat for ports:

```text
8092
8093
8094
8095
```

---

# 29. Enable Port-Based Sites

```bash
for SITE in \
    static1-port.conf \
    static2-port.conf \
    static3-port.conf \
    static4-port.conf \
    static5-port.conf \
    dynamic1-port.conf \
    dynamic2-port.conf \
    dynamic3-port.conf \
    dynamic4-port.conf \
    dynamic5-port.conf
do
    sudo a2ensite "$SITE"
done
```

Validate:

```bash
sudo apache2ctl configtest
```

Expected:

```text
Syntax OK
```

Reload:

```bash
sudo systemctl reload apache2
```

---

# 30. Verify Apache Is Listening on All Ports

Use:

```bash
sudo ss -lntp | grep apache2
```

Or:

```bash
sudo ss -lntp | grep -E ':80|:8081|:8082|:8083|:8084|:8085|:8091|:8092|:8093|:8094|:8095'
```

Expected conceptually:

```text
*:80
*:8081
*:8082
*:8083
*:8084
*:8085
*:8091
*:8092
*:8093
*:8094
*:8095
```

---

# 31. Test Domain-Based Sites

From a client machine:

```bash
curl -I http://static1.example.com
```

For a PHP site:

```bash
curl -I http://dynamic1.example.com
```

Check the actual response:

```bash
curl http://static1.example.com
```

---

# 32. Test Port-Based Sites

```bash
curl -I http://<EC2-PUBLIC-IP>:8081
```

```bash
curl -I http://<EC2-PUBLIC-IP>:8082
```

Dynamic:

```bash
curl -I http://<EC2-PUBLIC-IP>:8091
```

You can also test with the browser:

```text
http://<EC2-PUBLIC-IP>:8081
http://<EC2-PUBLIC-IP>:8082
http://<EC2-PUBLIC-IP>:8091
```

---

# 33. Testing Virtual Hosts Without DNS

If DNS is not ready, use the HTTP Host header:

```bash
curl -H "Host: static1.example.com" http://<EC2-PUBLIC-IP>/
```

This is extremely useful for testing domain-based virtual hosts before DNS propagation.

For example:

```bash
curl -H "Host: dynamic1.example.com" http://<EC2-PUBLIC-IP>/
```

---

# 34. Verify the Application Files

Static:

```bash
ls -la /var/www/apps/static1/public
```

Dynamic:

```bash
ls -la /var/www/apps/dynamic1/public
```

Check ownership:

```bash
ls -ld /var/www/apps/*
```

Check the web-root permissions:

```bash
namei -l /var/www/apps/static1/public
```

---

# 35. Apache Logs

Each virtual host should have its own log files.

Example:

```bash
sudo tail -f /var/log/apache2/static1-access.log
```

Error log:

```bash
sudo tail -f /var/log/apache2/static1-error.log
```

Dynamic application:

```bash
sudo tail -f /var/log/apache2/dynamic1-error.log
```

All Apache logs:

```bash
sudo ls -lh /var/log/apache2/
```

---

# 36. Useful Apache Commands

### Show configuration syntax

```bash
sudo apache2ctl configtest
```

### Show virtual hosts

```bash
sudo apache2ctl -S
```

### Show compiled modules

```bash
apache2ctl -M
```

### Show Apache version

```bash
apache2 -v
```

### Reload after configuration changes

```bash
sudo systemctl reload apache2
```

### Restart

```bash
sudo systemctl restart apache2
```

### Status

```bash
sudo systemctl status apache2
```

### Check if running

```bash
systemctl is-active apache2
```

---

# 37. Find All Enabled Websites

```bash
ls -l /etc/apache2/sites-enabled/
```

Alternative:

```bash
find /etc/apache2/sites-enabled/ -maxdepth 1 -type l -ls
```

Show all Apache virtual hosts:

```bash
sudo apache2ctl -S
```

The second command is generally more useful because it shows how Apache interprets the configuration.

---

# 38. Troubleshooting

## 38.1 Apache fails after a configuration change

Run:

```bash
sudo apache2ctl configtest
```

Then inspect:

```bash
sudo systemctl status apache2
```

And:

```bash
sudo journalctl -u apache2 -n 100 --no-pager
```

Do not repeatedly restart Apache without checking the syntax error.

---

## 38.2 Website shows the wrong application

Check:

```bash
sudo apache2ctl -S
```

Verify:

- `ServerName`
- `<VirtualHost>`
- port
- enabled site
- DNS
- `DocumentRoot`

For domain testing:

```bash
curl -H "Host: static1.example.com" http://<EC2-IP>/
```

---

## 38.3 403 Forbidden

Check:

```bash
ls -ld /var/www/apps/static1
ls -ld /var/www/apps/static1/public
```

Check permissions:

```bash
namei -l /var/www/apps/static1/public
```

Check the error log:

```bash
sudo tail -n 100 /var/log/apache2/static1-error.log
```

---

## 38.4 404 Not Found

Check:

```bash
ls -la /var/www/apps/static1/public
```

Verify the expected file exists:

```bash
ls -l /var/www/apps/static1/public/index.html
```

For PHP:

```bash
ls -l /var/www/apps/dynamic1/public/index.php
```

---

## 38.5 PHP code downloads instead of executing

Check:

```bash
php --version
```

Check Apache modules:

```bash
apache2ctl -M | grep php
```

Check the package:

```bash
dpkg -l | grep -E 'php|libapache2-mod-php'
```

Restart:

```bash
sudo systemctl restart apache2
```

---

## 38.6 Port is not reachable

Check Apache:

```bash
sudo ss -lntp | grep 8081
```

Check AWS security group rules.

Check Ubuntu firewall:

```bash
sudo ufw status
```

If UFW is enabled, ensure the required port is allowed.

---

# 39. Security Best Practices

## 39.1 Prefer SSM over SSH

Do not expose port 22 unless there is a justified operational requirement.

## 39.2 Use HTTPS

For production domains:

```text
HTTP :80
   |
   v
HTTPS :443
```

Redirect HTTP to HTTPS after certificates are configured.

## 39.3 Disable directory listing

Use:

```apache
Options -Indexes
```

## 39.4 Avoid unnecessary `.htaccess`

If you control the Apache configuration, prefer:

```apache
AllowOverride None
```

This prevents per-directory `.htaccess` files from overriding server configuration and avoids unnecessary filesystem lookups.

Use `AllowOverride All` only when the application genuinely requires `.htaccess`.

## 39.5 Keep secrets outside the web root

Do not store:

```text
.env
database passwords
private keys
AWS credentials
API secrets
```

inside publicly served directories.

## 39.6 Least privilege

Application files should not be universally writable.

Avoid:

```bash
chmod -R 777 /var/www
```

Do not use it as a troubleshooting shortcut.

## 39.7 Use Elastic IP or DNS architecture

A normal EC2 public IPv4 address can change after certain lifecycle operations.

For production, use an Elastic IP or, preferably, a load balancer/CDN architecture.

## 39.8 Database separation

For production:

```text
EC2 / Apache
      |
      v
Amazon RDS
```

is generally preferable to running MySQL on the same web server.

---

# 40. Recommended Production Architecture

For a production environment, a better AWS architecture is:

```text
                    Internet
                       |
                       v
                 Route 53 DNS
                       |
                       v
              CloudFront / ALB
                       |
                  HTTPS :443
                       |
                       v
              EC2 Apache Web Tier
                       |
          +------------+------------+
          |            |            |
       Static       PHP Apps     Other Apps
          |            |
          |            v
          |          RDS
          |
       S3 / CloudFront
```

For a simple lab or internal environment:

```text
Internet
   |
   v
EC2 Public IP
   |
   v
Apache
   |
   +-- 5 Static Apps
   +-- 5 PHP Apps
```

---

# 41. About `.htaccess`

`.htaccess` is a per-directory Apache configuration file.

It allows application-specific Apache behavior without changing the main virtual-host configuration.

For example, an application may use:

```text
/var/www/apps/dynamic1/public/.htaccess
```

However, if you control the server configuration, putting rules directly in the virtual-host configuration is usually preferable.

Recommended default:

```apache
AllowOverride None
```

If the application explicitly requires `.htaccess`:

```apache
AllowOverride FileInfo
```

or another narrowly scoped setting appropriate to the rules being used.

Avoid:

```apache
AllowOverride All
```

unless there is a specific reason.

---

# 42. About `.htpasswd`

`.htpasswd` stores usernames and password hashes used by Apache Basic Authentication.

It is commonly paired with authentication configuration.

Create a password file:

```bash
sudo htpasswd -c /etc/apache2/.htpasswd admin
```

Never put `.htpasswd` inside a public web root.

Example location:

```text
/etc/apache2/.htpasswd
```

---

# 43. Why `PidFile` Exists

Apache uses a PID file to store the process ID of the main Apache process.

Example concept:

```text
/var/run/apache2/apache2.pid
```

The actual location can be controlled through environment variables such as:

```text
${APACHE_PID_FILE}
```

Apache's `envvars` file provides environment values used by the Debian/Ubuntu Apache service configuration.

Do not manually modify PID files during normal operation.

---

# 44. Replication Checklist

Use this checklist when building the same environment again.

## AWS

- [ ] AWS CLI configured
- [ ] Correct region selected
- [ ] VPC selected
- [ ] Public subnet selected
- [ ] Security group created
- [ ] HTTP 80 allowed if required
- [ ] HTTPS 443 allowed if required
- [ ] Application ports restricted to required sources
- [ ] IAM instance profile with SSM permissions
- [ ] EC2 launched
- [ ] Public IP / Elastic IP available
- [ ] SSM connection tested

## Linux

- [ ] `apt update`
- [ ] OS checked
- [ ] Apache installed
- [ ] Apache enabled
- [ ] Apache running
- [ ] PHP installed
- [ ] MySQL client installed if required
- [ ] Disk checked
- [ ] Memory/CPU checked

## Applications

- [ ] `/var/www/apps` created
- [ ] Separate directory per application
- [ ] `public` directory created
- [ ] Static files deployed
- [ ] PHP applications deployed
- [ ] Ownership verified
- [ ] Permissions verified

## Apache

- [ ] Default site reviewed/disabled
- [ ] Domain-based `.conf` files created
- [ ] Port-based `.conf` files created if required
- [ ] `sites-available` used
- [ ] Sites enabled
- [ ] `ports.conf` updated for custom ports
- [ ] `apache2ctl configtest` returns `Syntax OK`
- [ ] `apache2ctl -S` reviewed
- [ ] Apache reloaded
- [ ] Apache status verified

## DNS

- [ ] DNS A records created
- [ ] DNS resolves to expected IP
- [ ] Domain-based `curl` test completed
- [ ] Host-header test completed if DNS is pending

## Security

- [ ] HTTPS configured for production
- [ ] Directory listing disabled
- [ ] Secrets outside document root
- [ ] No `777` permissions
- [ ] SSH not publicly exposed unless required
- [ ] Application ports not unnecessarily public
- [ ] Logs monitored

---

# 45. Quick End-to-End Command Sequence

For a fresh Ubuntu EC2 instance:

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y apache2
sudo systemctl enable --now apache2

sudo apt install -y php libapache2-mod-php php-mysql
sudo apt install -y mysql-client unzip

sudo mkdir -p /var/www/apps/{static1,static2,static3,static4,static5,dynamic1,dynamic2,dynamic3,dynamic4,dynamic5}/public

sudo chown -R www-data:www-data /var/www/apps

sudo find /var/www/apps -type d -exec chmod 755 {} \;
sudo find /var/www/apps -type f -exec chmod 644 {} \;

sudo a2dissite 000-default.conf

sudo apache2ctl configtest

sudo systemctl reload apache2

sudo apache2ctl -S
```

Then:

1. Deploy each application.
2. Create each virtual-host configuration.
3. Enable the sites.
4. Configure DNS.
5. Configure HTTPS.
6. Validate with `apache2ctl -S`.
7. Test every application.
8. Review logs.

---

# 46. Important Distinction: Domain-Based vs Port-Based Hosting

### Domain-based

```text
http://static1.example.com
http://static2.example.com
http://dynamic1.example.com
```

All can use:

```text
EC2 :80
```

Apache chooses the virtual host using the HTTP `Host` header.

### Port-based

```text
http://EC2-IP:8081
http://EC2-IP:8082
http://EC2-IP:8091
```

Apache chooses the virtual host based on the listening port.

### Production recommendation

Prefer:

```text
Domain
  +
HTTPS :443
  +
Load Balancer / Reverse Proxy
```

rather than exposing ten separate public ports.

---

# 47. Final Validation

Run all of these before declaring the server complete:

```bash
sudo apache2ctl configtest
sudo apache2ctl -S
sudo systemctl is-active apache2
sudo ss -lntp
```

Check the websites:

```bash
curl -I http://static1.example.com
curl -I http://static2.example.com
curl -I http://static3.example.com
curl -I http://static4.example.com
curl -I http://static5.example.com

curl -I http://dynamic1.example.com
curl -I http://dynamic2.example.com
curl -I http://dynamic3.example.com
curl -I http://dynamic4.example.com
curl -I http://dynamic5.example.com
```

Check the port-based applications:

```bash
for PORT in 8081 8082 8083 8084 8085 8091 8092 8093 8094 8095
do
    echo "Testing port $PORT"
    curl -I --max-time 5 "http://<EC2-PUBLIC-IP>:$PORT"
done
```

---

# 48. Reference Command Summary

| Requirement | Command |
|---|---|
| Update packages | `sudo apt update && sudo apt upgrade -y` |
| OS information | `cat /etc/os-release` |
| CPU count | `nproc` |
| Install Apache | `sudo apt install -y apache2` |
| Apache version | `apache2 -v` |
| Enable Apache | `sudo systemctl enable apache2` |
| Start Apache | `sudo systemctl start apache2` |
| Apache status | `sudo systemctl status apache2` |
| Install PHP | `sudo apt install -y php libapache2-mod-php php-mysql` |
| PHP version | `php --version` |
| MySQL client | `sudo apt install -y mysql-client` |
| Apache main directory | `cd /etc/apache2` |
| Available sites | `ls /etc/apache2/sites-available/` |
| Enabled sites | `ls -l /etc/apache2/sites-enabled/` |
| Enable site | `sudo a2ensite name.conf` |
| Disable site | `sudo a2dissite name.conf` |
| Enable module | `sudo a2enmod module_name` |
| Disable module | `sudo a2dismod module_name` |
| Config test | `sudo apache2ctl configtest` |
| Show vhosts | `sudo apache2ctl -S` |
| Reload Apache | `sudo systemctl reload apache2` |
| Apache modules | `apache2ctl -M` |
| Listening ports | `sudo ss -lntp` |
| Access log | `sudo tail -f /var/log/apache2/<site>-access.log` |
| Error log | `sudo tail -f /var/log/apache2/<site>-error.log` |

---

# 49. Final Principle

The repeatable pattern is:

```text
AWS
 |
 +-- VPC / Public Subnet
 |
 +-- Security Group
 |
 +-- IAM Role -> SSM
 |
 +-- EC2
      |
      +-- Linux
      |
      +-- Apache
      |
      +-- /var/www/apps/
      |     |
      |     +-- static1/public
      |     +-- static2/public
      |     +-- static3/public
      |     +-- static4/public
      |     +-- static5/public
      |     +-- dynamic1/public
      |     +-- dynamic2/public
      |     +-- dynamic3/public
      |     +-- dynamic4/public
      |     +-- dynamic5/public
      |
      +-- /etc/apache2/
            |
            +-- ports.conf
            |
            +-- sites-available/
            |
            +-- sites-enabled/
```

The operational workflow is:

```text
Create EC2
   ↓
Connect through SSM
   ↓
Install Apache/PHP
   ↓
Create isolated application directories
   ↓
Deploy application files
   ↓
Create VirtualHost configuration
   ↓
Enable site
   ↓
Validate configuration
   ↓
Reload Apache
   ↓
Configure DNS
   ↓
Test domain/port
   ↓
Configure HTTPS
   ↓
Monitor logs
```

This structure can be reused for additional applications by following the same naming convention:

```text
/var/www/apps/<application>/public
/etc/apache2/sites-available/<application>.conf
/etc/apache2/sites-enabled/<application>.conf
```

For production, keep the application configuration, secrets, database, TLS termination, networking, monitoring, and deployment process separated from the basic Apache virtual-host configuration.
