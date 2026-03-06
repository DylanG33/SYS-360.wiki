# Labs 5-1, 5-2, and 5-3 - AWS LAMP Stack and WordPress

These three labs all build on each other to set up a full LAMP stack (Linux, Apache, MariaDB, PHP) on an AWS EC2 instance and deploy WordPress on top of it. Since they follow a single continuous workflow, I combined them into one tech journal for clarity.

Lab 5-1 covers installing the LAMP server and verifying it works. Lab 5-2 covers securing MariaDB and installing phpMyAdmin. Lab 5-3 covers installing and configuring WordPress.

## Lab 5-1: Installing the LAMP Server

### Connecting and Updating

1. SSH into the EC2 instance using the key pair:

   ```
   ssh -i AtHome-AWS.pem ec2-user@54.160.142.193
   ```

2. Verify group membership after connecting. The ec2-user should be in the apache group:

   ```
   groups
   ```

<img src="https://github.com/user-attachments/assets/2abde265-4d37-4748-b4a0-8580814c0506" />

3. Update all packages on the instance:

   ```
   sudo dnf upgrade -y
   ```

### Installing Apache, PHP, and MariaDB

4. Install Apache, PHP, and related packages:

   ```
   sudo dnf install -y httpd wget php-fpm php-mysqli php-json php php-devel
   ```

5. Install MariaDB:

   ```
   sudo dnf install mariadb105-server
   ```

6. Start Apache and enable it on boot:

   ```
   sudo systemctl start httpd
   sudo systemctl enable httpd
   ```

7. Verify Apache is running:

   ```
   sudo systemctl status httpd
   ```

<img src="https://github.com/user-attachments/assets/00fdf2da-a8dd-4647-8786-8373fa77e3c2" />

### Setting File Permissions

8. Add ec2-user to the apache group (if not already done):

   ```
   sudo usermod -a -G apache ec2-user
   ```

9. Set ownership and permissions on the web root:

   ```
   sudo chown -R ec2-user:apache /var/www
   sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
   find /var/www -type f -exec sudo chmod 0664 {} \;
   ```

### Testing the LAMP Server

10. Create a PHP info page to test:

    ```
    echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
    ```

11. Open a browser and navigate to `http://54.160.142.193/phpinfo.php`. The PHP information page should display, confirming Apache and PHP are working.

<img src="https://github.com/user-attachments/assets/b429b379-d2cf-4436-9cb8-cb0f8abc06aa" />

12. Delete the phpinfo page after verifying:

    ```
    rm /var/www/html/phpinfo.php
    ```

## Lab 5-2: Securing MariaDB and Installing phpMyAdmin

### Securing MariaDB

13. Start MariaDB:

    ```
    sudo systemctl start mariadb
    ```

14. Run the secure installation script:

    ```
    sudo mysql_secure_installation
    ```

    Answer the prompts as follows:
    - Enter current root password: (press Enter, no password set by default)
    - Switch to unix_socket authentication: n
    - Change root password: n (already set)
    - Remove anonymous users: y
    - Disallow root login remotely: y
    - Remove test database: y
    - Reload privilege tables: y

<img src="https://github.com/user-attachments/assets/46f52757-875d-4ae8-bd29-69511705901e" />

15. Enable MariaDB to start on boot:

    ```
    sudo systemctl enable mariadb
    ```

### Installing phpMyAdmin

16. Install required PHP dependencies:

    ```
    sudo dnf install php-mbstring php-xml -y
    ```

17. Restart Apache and php-fpm:

    ```
    sudo systemctl restart httpd
    sudo systemctl restart php-fpm
    ```

18. Download and extract phpMyAdmin to the web root:

    ```
    cd /var/www/html
    wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
    mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1
    rm phpMyAdmin-latest-all-languages.tar.gz
    ```

19. Navigate to `http://54.160.142.193/phpMyAdmin/` in a browser. The phpMyAdmin login page should appear.

<img src="https://github.com/user-attachments/assets/9da708b3-448a-43bd-b5cf-0b17427148a6" />

20. Log in with the root user and the MariaDB root password. The phpMyAdmin dashboard shows the database server information: MariaDB 10.5.29, Apache 2.4.66, PHP 8.5.1.

<img src="https://github.com/user-attachments/assets/9e94f780-958d-408c-8b7b-9b3466fb5e62" />

## Lab 5-3: Installing WordPress

### Creating the WordPress Database

21. Download and extract WordPress:

    ```
    cd ~
    wget https://wordpress.org/latest.tar.gz
    tar -xzf latest.tar.gz
    ```

22. Log into MariaDB and create a database and user for WordPress:

    ```
    mysql -u root -p
    ```

    ```sql
    CREATE USER 'wordpress-user'@'localhost' IDENTIFIED BY 'your_strong_password';
    CREATE DATABASE `wordpress-db`;
    GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "wordpress-user"@"localhost";
    FLUSH PRIVILEGES;
    exit
    ```

### Configuring WordPress

23. Create the wp-config.php file from the sample:

    ```
    cp wordpress/wp-config-sample.php wordpress/wp-config.php
    ```

24. Edit wp-config.php and update the database settings:

    ```
    nano wordpress/wp-config.php
    ```

    Change the following lines:
    - `DB_NAME` to `wordpress-db`
    - `DB_USER` to `wordpress-user`
    - `DB_PASSWORD` to the password you set

    Also replace the Authentication Keys and Salts section with unique values generated from `https://api.wordpress.org/secret-key/1.1/salt/`.

### Deploying WordPress

25. Copy the WordPress files to the Apache document root:

    ```
    cp -r wordpress/* /var/www/html/
    ```

26. Enable WordPress permalinks by editing the Apache configuration:

    ```
    sudo nano /etc/httpd/conf/httpd.conf
    ```

    Find the `<Directory "/var/www/html">` section and change `AllowOverride None` to `AllowOverride All`.

<img src="https://github.com/user-attachments/assets/246c0794-3d16-4004-a8c3-fb0d6e76274c" />

27. Install the PHP graphics library for image handling:

    ```
    sudo yum install php-gd
    ```

    Verify installed PHP packages:

    ```
    sudo yum list installed | grep php
    ```

<img src="https://github.com/user-attachments/assets/d642fff1-a77f-47e2-b2dd-7f7e174315d7" />

28. Set proper file ownership and permissions for Apache:

    ```
    sudo chown -R apache /var/www
    sudo chgrp -R apache /var/www
    sudo chmod 2775 /var/www
    find /var/www -type d -exec sudo chmod 2775 {} \;
    find /var/www -type f -exec sudo chmod 0664 {} \;
    ```

29. Restart Apache and enable both services on boot:

    ```
    sudo systemctl restart httpd
    sudo systemctl enable httpd && sudo systemctl enable mariadb
    ```

### Running the WordPress Installer

30. Open a browser and navigate to `http://54.160.142.193`. The WordPress installation wizard runs. Set the site title to "wordpress-dylan" and complete the setup.

31. After installation, the WordPress admin dashboard is accessible at `http://54.160.142.193/wp-admin/`. The site is running WordPress 6.9.1 with the Twenty Twenty-Five theme.

<img src="https://github.com/user-attachments/assets/bdd08548-a230-4bfd-a86e-b17f5ab711b4" />

32. The public-facing WordPress site is live at `http://54.160.142.193` with the default "Hello world!" post.

<img src="https://github.com/user-attachments/assets/da6edd32-2827-4cb0-a2ce-d30e3e5f1441" />

Link: http://54.160.142.193/