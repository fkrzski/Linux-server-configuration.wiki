# Python installation
#### 1. Update and upgrade `apt` package manager
```shell
sudo apt update && sudo apt upgrade -y
```

#### 2. Install required packages
```shell
sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libreadline-dev libffi-dev libsqlite3-dev wget libbz2-dev -y
```

#### 3. Download Python from official website
You can select another version from [here](https://www.python.org/ftp/python/)
```shell
wget https://www.python.org/ftp/python/3.10.0/Python-3.10.0.tgz
```

#### 4. Unzip downloaded package to install
```shell
sudo tar -xvf Python-3.10.0.tgz
```

#### 5. Enter Python folder
```shell
cd Python-3.10.0
```

#### 6. Run configure script for Python
```shell
sudo ./configure --enable-optimizations
```

#### 7. Make Python installation
```shell
sudo make -j 2
```

#### 8. Make alt-install for Python
```shell
sudo make altinstall
```

#### 9. Check installation
```shell
sudo python3.10 --version
```

# PIP3 installation
#### 1. Install required packages
```shell
sudo apt install python3-venv python3-pip -y
```

#### 2. Install PIP and automatically upgrade
```shell
sudo pip3 install --upgrade pip
```

# Change default version of Python
#### 1. Update alternatives for Python
You need to change `/usr/local/bin/python3.10` to path to Python version that you want to set as default. <br>
`1` number is a priority. `1` is the highest.
```shell
sudo update-alternatives --install /usr/bin/python python /usr/local/bin/python3.10 1
```