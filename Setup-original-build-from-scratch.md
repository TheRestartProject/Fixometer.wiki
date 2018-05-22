## Installation steps:

1. Clone the build: https://github.com/TheRestartProject/Fixometer.git
2. Create an instance in MAMP under any URL e.g. `fixometer.test`, which points to the root directory
3. Create a new DB in phpmyadmin called `fixometer_dev` and import the individual migrations from `data/migrations`
4. Copy the `config/config.example.php` to `config/config.php`, making sure the following is there:

     >  define( 'SYSTEM_STATUS', 'development');<br/>
     <br/>
     /** Wordpress Remote Publishing endpoint **/<br/>
     define('WP_XMLRPC_ENDPOINT', 'http://wordpress.yavin/xmlrpc.php');<br/>
     define('WP_XMLRPC_USER', 'xml-bot');<br/>
     define('WP_XMLRPC_PSWD', 'dna%ba$MXF\^x6#UW$fuigUkX');

5. Copy `config/database.example.php` to `config/database.php, adding:

     >  define('DBTYPE', 'mysql');                                                              
     define('DBUSER', 'root');<br/>
     define('DBPASS', 'root');     
     define('DBNAME', 'fixometer_dev');<br/> 
     define('DBHOST', 'localhost');<br/>  

6. Run `composer install` followed by `composer update`
7. Lastly, run `npm install`

## Creating a login: (Subject to Change)

Since there is no way to create a login without an Admin I've had to get a bit creative to get a working user (since you can't add a user to the DB either!). So to create a user:

1. Comment out lines `330-340` and `459-463` in the file `usercontroller.ctrl.php`
2. Then go to the URL `user/create` you should now be able to fill in some login details
3. Once this has been filled out and submitted it will send an email to the email address supplied in the creation
4. Click on the link in the email and set your password
5. Afterward, comment the lines mentioned in step 1 back in and you should be good to go!

**NB:** Also it is worth mentioning that I got an error when I logged in as an admin, there seems to be a division by zero in the file `admincontroller.ctrl.php` to fix this I added the following on line 32:

    if ($this->TotalWeight != 0) {
         $this->EmissionRatio = $this->TotalEmission / $this->TotalWeight;
    } else {
          $this->EmissionRatio = $this->TotalEmission;
    }
