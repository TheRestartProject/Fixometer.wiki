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
* PHP
  - need pdo_mysql
* Apache

## Create MySQL DB

* Create new database - e.g. `fixometer_dev`.  Use command line or phpmyadmin.

```
$ mysql -u root -p
mysql> create database fixometer_dev;
```

* create a DB user for it

* seed it with dummy data

```
mysql> source data/seed.sql;
```

* be aware of definer views
  - they are tied to specific install of MySQL
  
## Setup site in Apache

* create symlink to source files in /var/www/

```
sudo ln -s /home/neil/Code/fixometer /var/www/fixometer.dev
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
define('DBPASS', 'p4ssw0rd');     
define('DBNAME', 'fixometer_dev'); 
define('DBHOST', 'localhost');  
```
