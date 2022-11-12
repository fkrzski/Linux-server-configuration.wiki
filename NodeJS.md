#### 1. Add `.deb` package to package manager
Replace `16.x` with wanted version of NodeJS
```shell
curl -s https://deb.nodesource.com/setup_16.x | sudo bash
```

#### 2. Install NodeJS using `apt` package manager
```shell
sudo apt install nodejs -y
```

#### 3. Check installation
```shell
sudo node -v
```