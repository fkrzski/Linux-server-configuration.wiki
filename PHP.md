# Installation

#### 1. Update and upgrade `apt` package manager
```shell
sudo apt update && sudo apt upgrade -y
```

#### 2. Install required packages
```shell
sudo apt install -y lsb-release ca-certificates apt-transport-https software-properties-common gnupg2
```

#### 3. Add Ondrej Surý repository to sources list to be able to download and install PHP 8.*
```shell
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/sury-php.list
```

#### 4. Sign GPG (apt-key) key
```shell
wget -qO - https://packages.sury.org/php/apt.gpg | sudo apt-key add -
```

#### 5. Update `apt` package manager
```shell
sudo apt update
```

#### 6. Install PHP
You can replace with any other version of PHP, for example `php5.6`
```shell
sudo apt install php8.1 -y 
```

#### 7. Check installation
```shell
php --version
```

# Optional configuration
All changes are in `php.ini` file. If you want set changes for CLI you need to update `.ini` file from `/etc/php/8.1/cli/` directory. But if you want changes for websites you need to change `.ini` file from `/etc/php/8.1/apache2/` directory
```shell
sudo nano /etc/php/8.1/cli/php.ini
```

After changing in `apache2` directory you must ***ALWAYS*** restart Apache2 server
```shell
sudo systemctl restart apache2
```

In `nano` you can go to specific line using CTRL + SHIFT + - , typing line number and pressing ENTER

#### Bigger POST upload size
```shell
post_max_size = 16M # Line 698
```

#### Bigger file upload size
```shell
upload_max_filesize = 16M # Line 850
```

#### More memory limit
```shell
memory_limit = 256M # Line 430
```