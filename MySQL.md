# Installation
#### 1. Update and upgrade `apt` package manager
```shell
sudo apt update && sudo apt upgrade -y
```

#### 2. Install required packages
``` shell
sudo apt install gnupg wget -y
```
#### 3. Download MySQL `.deb` package
You can download another version of MySQL form [here](https://dev.mysql.com/downloads/)
```shell
# Example link, you put your link after wget
wget https://dev.mysql.com/get/mysql-apt-config_0.8.22-1_all.deb
```

#### 4. Add downloaded `.deb` package to package manager
Run your dpkg package with the `-i` flag, that indicates that you’d like to install from the specified file and `*` char depends all files that's name start from `mysql-apt-config`
```shell
sudo dpkg -i mysql-apt-config*
```
When you see screen with MySQL and MySQL tools select menu, select mysql-8 and press ENTER, press TAB and ENTER.

#### 5. Update `apt` package manager
```shell
sudo apt update
```

#### 6. Install MySQL server
```shell
sudo apt install mysql-server -y
```
During installation, you must set root account password and select authentication plugin. I recommend `Strong password encryption`

#### 7. Check installation
```shell
sudo mysql --version
```

# Configuration
#### 1. Run secure installation and configure MySQL
```shell
sudo mysql_secure_installation
```
During installation, you need to configure the password validation level, choose whether you want to change the root password (if set), delete anonymous users or not, prohibit remote root login, delete the test database and reload the permissions. <br>
I recommend: 2, No (if set), Yes, Yes, Yes, Yes
