## AWS EC2 File Upload and Deployment Guide

### 1. Connect to Your EC2 Instance
Use SSH to connect to your instance:
```bash
ssh -i /path/to/your-key.pem ec2-user@ec2-xx-xx-xx-xx.compute-1.amazonaws.com
```

### 2. Install Apache and Git (if not installed)
Install Apache and Git on your EC2 instance:
```bash
# Amazon Linux/RedHat/CentOS
sudo yum update -y && sudo yum install -y httpd git   
# Ubuntu/Debian
sudo apt update && sudo apt install -y apache2 git     
```

### 3. Start Apache
Start the Apache web server and enable it at boot:
```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

### 4. Upload Files
#### Using Git
Clone your repository and move the files to the Apache directory:
```bash
git clone https://github.com/yourusername/yourrepository.git
sudo rsync -av --exclude='.git' yourrepository/ /var/www/html/
```
#### Using SCP
If you prefer not to use Git, use SCP to upload files directly from your local machine:
```bash
scp -i /path/to/your-key.pem /path/to/your/file.txt ec2-user@ec2-xx-xx-xx-xx.compute-1.amazonaws.com:/var/www/html/
```

#### Using WGET
```bash
wget https://github.com/yourusername/yourrepository/archive/refs/heads/main.zip
sudo unzip main.zip -d /var/www/html/
```


### 5. Set Permissions
Adjust the permissions to ensure Apache can serve the files:
```bash
sudo chown -R apache:apache /var/www/html
sudo chmod -R 755 /var/www/html
```

### 6. Restart Apache
Apply configuration changes by restarting Apache:
```bash
sudo systemctl restart httpd
```

### 7. Verify Deployment
Access your application by visiting the public IP address of your EC2 instance in a web browser.

### Conclusion
This guide covers the basic steps to upload files to an AWS EC2 instance and deploy a web application using Apache. Adjust this guide based on your specific application requirements and security practices.