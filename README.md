# Valet Linux Plus install in Linux PC

![Valet Linux Plus Logo](https://valetlinux.plus/img/valet-logo.png)

### Phase 1: System Update & Basic Tools
First, ensure your system is up to date and install essential utilities.
```
sudo apt update && sudo apt upgrade -y
```  
```
sudo apt install curl git unzip libnss3-tools jq -y
```
### Phase 2: Install PHP
Valet is a PHP-based tool, so you need PHP and its common extensions. We will use the most stable version (8.2/8.3).
```
sudo add-apt-repository ppa:ondrej/php -y
```
```
sudo apt update
```
```
sudo apt install php8.2 php8.2-cli php8.2-common php8.2-curl php8.2-mbstring php8.2-xml php8.2-zip php8.2-mysql php8.2-fpm php8.2-sqlite3 -y
```

### Phase 3: Install Composer
Composer is the dependency manager for PHP, which we will use to install Valet globally.
```
curl -sS https://getcomposer.org/installer | php
```
```
sudo mv composer.phar /usr/local/bin/composer
```
### Phase 4: Install Valet Linux Plus
Now, download Valet Linux Plus using Composer.
```
composer global require genesisweb/valet-linux-plus
```
**Crucial Step: Update your System PATH** You must tell Linux where to find the `valet` command. Run these two commands:
```
echo 'export PATH="$PATH:$HOME/.config/composer/vendor/bin"' >> ~/.bashrc
```
```
source ~/.bashrc
```

### Phase 5: Final Installation
Valet needs a small tool called **`xsel`** to manage your clipboard (for copying URLs etc.).
```
sudo apt update && sudo apt install xsel -y
```
### Fix Folder Permissions

Run this command to make sure **you** own your configuration directory:
```
sudo chown -R $USER:$USER /home/yourusername/.config
```
### Manually create the Valet config directories
```
mkdir -p ~/.config/valet/Log
mkdir -p ~/.config/valet/Nginx
mkdir -p ~/.config/valet/Drivers
mkdir -p ~/.config/valet/Sites
mkdir -p ~/.valet
```
Now run the Valet installer. This command will automatically handle **Nginx**, **Dnsmasq**, and other necessary services for you.
```
valet install
```

After that you will be asked to provide db user password, provide that.
```
mkdir ~/www
cd ~/www
valet park
```
Directory will be added to Valet's paths. 

### Phase 6: Test 
```
mkdir my-test
echo '<?php echo "<h1>Valet is working!</h1>";' > my-test/index.php
```

http://my-test.test/
run on browser, it will show   <b>Valet is working!


### Phase 7: Database Setup (Optional but Recommended)

If you need a database for your projects, install MariaDB:
```
sudo apt install mariadb-server -y
```
```
sudo mysql_secure_installation
```
### Phase 8: Install phpmyadmin
```
cd ~/www
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
```

### Extract and Rename the Folder

Extract the files and rename the folder to exactly `phpmyadmin` so that Valet can serve it as `phpmyadmin.test`:

```
# Extract the files
tar -xvzf phpMyAdmin-latest-all-languages.tar.gz

# Rename the extracted folder (the folder name usually starts with 'phpMyAdmin-...')
mv phpMyAdmin-*-all-languages phpmyadmin

# Clean up the downloaded zip file
rm phpMyAdmin-latest-all-languages.tar.gz
```

###  Configure phpMyAdmin
phpMyAdmin requires a temporary directory to work correctly. Create it and set the permissions:
```
mkdir -p ~/www/phpmyadmin/tmp
chmod 777 ~/www/phpmyadmin/tmp
```
### Set password for root user
```
sudo mysql -u root
```
```
ALTER USER 'root'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('your_new_password');
```
```
FLUSH PRIVILEGES;
EXIT;
```
<b>Visit in Browser</b>
Now, open your browser and go to: http://phpmyadmin.test
