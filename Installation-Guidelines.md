These instructions currently assume you are using Ubuntu 16.10.

## Get code

* Clone locally, e.g. to ~/Code

```
$ cd ~/Code
$ git clone https://github.com/therestartproject/fixometer
$ cd fixometer
```

## Install dependencies

* MySQL

```
sudo apt install mysql-server
```

* PHP

e.g.

```
sudo apt install php5 php5-mysql
```

* Apache

Probably installed with the PHP install, however:

```
sudo apt install apache2
```

## Create MySQL DB

* Create new database - e.g. `fixometer_dev`.  Use command line or phpmyadmin.

```
$ mysql -u root -p
mysql> create database fixometer_dev;
```

* create a DB user for it

```
$ mysql -u root -p
mysql> create user 'fixometer_root'@'localhost' identified by 'str0ngp4ssw0rd!';
mysql> grant all privileges on fixometer_dev.* to 'fixometer_root'@'localhost';
```

* seed it with dummy data

```
mysql> source data/migrations/00001-InitialiseDB.sql;
```

* be aware of definer views
  - they are tied to specific username
  
## Setup site in Apache

* create symlink to source files in /var/www/

```
sudo ln -s /home/<username>/Code/fixometer /var/www/fixometer.dev
```

* create conf in sites-enabled

```
sudo vim /etc/apache2/sites-available/fixometer.dev.conf
```

```
<VirtualHost *:80>
	ServerAdmin webmaster@localhost
	ServerName fixometer.dev
	ServerAlias www.fixometer.dev
	DocumentRoot /var/www/fixometer.dev/public
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
        <Directory /var/www/fixometer.dev/public>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride all
            Order allow,deny
            allow from all
        </Directory>
</VirtualHost>
```

* add to available sites and reload

```
$ sudo a2ensite fixometer.dev
````

* Make sure mod_rewrite is enabled

```
$ sudo a2enmod rewrite
```

* Reload apache2 config:

```
$ sudo service apache2 reload
```

* add to /etc/hosts

``` 
sudo vim /etc/hosts
```

Add

```
127.0.0.1        fixometer.dev
```

## Configure

* Copy `config/config.example.php` to `config/config.php` and amend as necessary.

```
/** Wordpress Remote Publishing endpoint **/  
```

* Copy `config/database.example.php` to `config/database.php` and amend as necessary:

```
define('DBTYPE', 'mysql');                                                              
define('DBUSER', 'fixometer_root');
define('DBPASS', 'str0ngp4ssw0rd!');     
define('DBNAME', 'fixometer_dev'); 
define('DBHOST', 'localhost');  
```
