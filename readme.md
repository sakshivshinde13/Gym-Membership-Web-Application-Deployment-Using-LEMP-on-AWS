# Gym Membership Web Application Deployment Using LEMP on AWS
### Introduction
This project demonstrates the deployment of a Gym Membership Web Application on AWS EC2 using the LEMP stack. The application allows users to register and log in, with data securely processed by PHP and stored in a MariaDB database, while Nginx serves the web content over HTTP.
### Gym membership web architecture flowchart :
![alt text](image.png)
### Step 1 : Launch EC2 Instance for LEMP Stack Deployment
##### Key Configuration Details:
* Instance Name: LEMP-Gym
* Instance Type: t3.micro
* Key Pair: LEMP-key (for secure SSH access)
* AMI: Amazon Linux
* Security Group Rules:
* SSH (Port 22): Allowed from admin IP for secure server access
* HTTP (Port 80): Allowed from anywhere to access the web application
8 Networking: Instance launched inside a VPC with auto-assigned public IPv4 address
#### Step 2 : Connect to EC2 Instance Using SSH 
* ssh -i LEMP-key.pem ec2-user@ip
* Change hostname : sudo hostnamectl hostname Gym
![alt text](<Screenshot 2025-12-21 155146.png>)
### Step 3 : Create and Execute LEMP Installation Shell Script
* Write shell script file using vim LEMP.sh
* Press i to write
* sudo systemctl start nginx mariadb105-server php -y
* sudo systemctl start nginx mariadb php-fpm
* sudo systemctl enable nginx php-fpm mariadb
* for save press esc key then :wq (exit)
* sudo chmod +x LEMP.sh
* ./LEMP.sh : It is used to execute the shell script file that installs and configures the LEMP stack automatically
### Step 4 : Add Application Code to Web Root (Using Online Source)
###### Key Actions:
Navigate to the Nginx document root
Create required application files
Paste frontend and backend code into the files
* cd /usr/share/nginx/html
* sudo vim signup.html
* sudo vim submit.php
* sudo vim login.html
##### Database connection configuration (in submit.php)
* $servername = "localhost";

* $username   = "root";
* $password   = "root";
* $dbname     = "gym_portal";

### Step 5 : Configure MariaDB Database for Gym Membership Application
MariaDB is configured to create the gym_portal database and members table for securely storing gym membership and login data.
* sudo mysql -u root
* ALTER USER root@localhost IDENTIFIED BY 'root';
* CREATE DATABASE gym_portal;
* USE gym_portal;
* CREATE TABLE members (
    id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15) NOT NULL,
    gender VARCHAR(10) NOT NULL,
    membership_plan VARCHAR(50) NOT NULL,
    password VARCHAR(255) NOT NULL,
    join_date DATE NOT NULL DEFAULT CURRENT_DATE
);
* DESCRIBE members;
* INSERT INTO members (full_name, email, phone, gender, membership_plan, password)
VALUES (...);
* exit;
##### Password Security (submit.php)
Passwords are stored in hashed format using PHP before insertion
* $password = password_hash($_POST['password'], PASSWORD_DEFAULT);
### Step 6 : Nginx Web Server Configuration (nginx.conf)
The nginx.conf file is configured to handle HTTP requests and forward PHP files to PHP-FPM for backend processing.
* cd /etc/nginx
* sudo nano nginx.conf
![alt text](<Screenshot 2025-12-21 155402.png>)
### Step 7 : Install PHP MySQL Native Driver (mysqlnd) for PHP 8.4
The PHP MySQL Native Driver (mysqlnd) is required to allow PHP 8.4 scripts to communicate with the MariaDB database. Without this driver, PHP cannot execute database queries for login and signup functionality.
* sudo yum install php8.4-mysqlnd -y


![alt text](<Screenshot 2025-12-21 155237-1.png>)
### Step 8 : Restart Services and Access Application via HTTP
* sudo systemctl restart nginx mariadb php-fpm
* http://IP/signup.html

![alt text](<Screenshot 2025-12-21 153720.png>)

![alt text](<Screenshot 2025-12-21 153701.png>)

![alt text](<Screenshot 2025-12-21 155949.png>)
### Step 9 : Verify User Records in MariaDB Database
MariaDB is accessed to check whether user signup details are successfully inserted into the database after form submission.
* sudo mysql
* sudo mysql -u root -p : (pass:root)
* USE gym_portal;
* SELECT * FROM members;


![alt text](<Screenshot 2025-12-21 155306.png>)
 
### Summary 
In this project, a Gym Membership Web Application was successfully deployed on an AWS EC2 instance using the LEMP stack. The server was provisioned with Nginx, PHP-FPM, and MariaDB through an automated shell script. Frontend signup and login pages were deployed, and a backend PHP script was configured to handle user authentication. A MariaDB database was created to store user details securely, with password hashing implemented at the application level. The application was accessed via HTTP using the EC2 public IP, and database entries were verified to confirm successful data storage.












