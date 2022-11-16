# Installation

#### 1. Update and upgrade `apt` package manager
```shell
sudo apt update && sudo apt upgrade -y
```

#### 2. Install and enable required packages and extensions
#### &nbsp;&nbsp;&nbsp;&nbsp; 1. Install required packages
```shell
sudo apt install lsb-release apt-transport-https ca-certificates php8.1-imagick php8.1-intl php8.1-ldap -y
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 2. Open ***php.ini*** file
```shell
sudo nano /etc/php/8.1/apache2/php.ini
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 3. Uncomment below lines
```shell
extension=intl # Line 925 
extension=ldap # Line 927
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 4. Add following line at the end of `Dynamic extensions` section
```shell
extension=imagick # Line 956
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 4. Set your timezone in `Date` section
```shell
date.timezone = Europe/Warsaw # Line 969
```

#### 3. Install Postfix mail server
```shell
sudo apt-get install postfix
```
During installation, you need to select Postfix type (To finish guide select "Internet Site") and type your server domain (For example: domain.com).

#### 4. Verify installation and check that Postfix is running
```shell
sudo postconf mail_version
sudo systemctl status postfix
```

#### 5. Install Dovecot IMAP and POP3 server
```shell
sudo apt-get install dovecot-imapd dovecot-pop3d -y
```

#### 6. Restart Dovecot server
```shell
sudo systemctl restart dovecot
```

#### 7. Go to main Apache2 directory
```shell
cd /var/www/html/
```

#### 8. Download RoundCube archive
I am installing RC 1.6.0, but you can select RoundCube version [here](https://roundcube.net/download/).<br>
Remember to download ONLY COMPLETE versions

```shell
sudo wget https://github.com/roundcube/roundcubemail/releases/download/1.6.0/roundcubemail-1.6.0-complete.tar.gz
```

#### 9. Extract archive
```shell
sudo tar -xvf /var/www/html/roundcubemail-1.6.0-complete.tar.gz
```

#### 10. Change name of your directory with roundcube
```shell
sudo mv /var/www/html/roundcubemail-1.6.0 /var/www/html/roundcubemail
```

#### 11. Change owner and permissions to RoundCube directory
```shell
sudo chown -R www-data:www-data /var/www/html/roundcubemail/
sudo chmod 755 -R /var/www/html/roundcubemail/
```

#### 12. Prepare database for RoundCube
#### &nbsp;&nbsp;&nbsp;&nbsp; 1. Enter to MySQL
```shell
sudo mysql -u root -p
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 2. Create database for RoundCube
```mysql
CREATE DATABASE roundcube DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 3. Create RoundCube user
```mysql
CREATE USER roundcube@localhost IDENTIFIED BY 'password';
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 4. Grant privileges to created user for created database
```mysql
GRANT ALL PRIVILEGES ON roundcube.* TO roundcube@localhost;
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 5. Refresh privileges granted to users
```mysql
flush privileges;
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 6. Exit from MySQL
```shell
quit;
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 7. Import data from RoundCube initial SQL file
```shell
sudo mysql -u root -p roundcube < /var/www/html/roundcubemail/SQL/mysql.initial.sql
```

#### 13. Create Apache2 Virtual Host for RoundCube
```shell
sudo nano /etc/apache2/sites-available/roundcube.conf 
```

And paste below code 
```shell
<VirtualHost *:80>
    ServerName localhost
    DocumentRoot /var/www/html/roundcubemail/
    
    ErrorLog ${APACHE_LOG_DIR}/roundcube_error.log
    CustomLog ${APACHE_LOG_DIR}/roundcube_access.log combined
    
    <Directory />
        Options FollowSymLinks
        AllowOverride All
    </Directory>
    
    <Directory /var/www/html/roundcubemail/>
        Options FollowSymLinks MultiViews
        AllowOverride All
        Order allow,deny
        allow from all
    </Directory>
</VirtualHost>
```

#### 14. Enable created Virtual Host
```shell
sudo a2ensite roundcube.conf
```

#### 15. Reload Apache2 service to see effects
```shell
sudo systemctl reload apache2
```


# Configuration
#### 1. Enter RoundCube installer page
Go to page http://your-server.domain/roundcube/installer <br>

You should see something like this
![img.png](img.png)

#### 2. Press `NEXT` button on bottom section of page
![img_1.png](img_1.png)

#### 3. Set up config file
In database section type your credentials to `roundcube` database
![img_2.png](img_2.png)

In SMTP section set up SMTP port to 25
![img_9.png](img_9.png)

Select useful extensions
- Archive
- Emoticons
- Enigma
- Filesystem_attachments
- Hide_blockquote
- Markasjunk
- Newmail_notifier

#### 4. Click `CREATE CONFIG` button on bottom section of page
![img_3.png](img_3.png)

You should see this notification on the top
![img_4.png](img_4.png)

But if you see PHP file content, you should do this steps:
#### &nbsp;&nbsp;&nbsp; 1. Create config file for roundcube
```shell
sudo nano /var/www/html/roundcube/config/config.inc.php
```

#### &nbsp;&nbsp;&nbsp;&nbsp; 2. Paste content from RoundCube installer to this file
![img_10.png](img_10.png)

#### 5. Press `CONTINUE` button and test this 2 sections
![img_6.png](img_6.png)
If you see only `OK` after tests you can go forward

#### 6. Remove installer directory from RoundCube 
```shell
sudo rm -rf /var/www/html/roundcube/installer
```

#### 7. Set up defaults for sending mails from localhost and allow to log to SMTP with no password
#### &nbsp;&nbsp;&nbsp; 1. Open default RoundCube config file 
```shell
sudo nano /var/www/html/roundcube/config/defaults.inc.php
```

#### &nbsp;&nbsp;&nbsp; 2. Change following variables
```php
$config['smtp_host'] = 'localhost:25'; # Line 272
$config['smtp_user'] = ''; # Line 276
$config['smtp_pass'] = ''; # Line 280
```
Save and exit.

#### &nbsp;&nbsp;&nbsp; 3. Open Postfix main configuration file
```shell
sudo nano /etc/postfix/main.cf
```

#### &nbsp;&nbsp;&nbsp; 4. Tell Postfix to trust localhost
In second line add following expression
```shell
mynetworks_style = host
```

#### 8. Go to the RoundCube main page 
Enter link http://your-server.domain/roundcube <br>

You should see login page
![img_7.png](img_7.png)

#### 9. Login and start using RoundCube!
If you passed tests from installer you should have test messages in your inbox
![img_8.png](img_8.png)