## Installation steps:

1. Clone this repository and run `composer install` followed by `composer update`
2. Create a database on phpmyadmin called `fixometer_laravel` (to distinguish from the old build) and a host in MAMP which points to the public folder (e.g. fixometer-laravel.local)
3. Duplicate the `.env.example` file and rename the new file to `.env`
4. Then add the necessary details to the new `.env` file, i.e. the `DB_DATABASE` variable will be set to `fixometer_laravel`as mentioned in a previous step, also the `APP_URL` field will be the URL that you created for your host in MAMP (which would be `http://fixometer-laravel.local:8888` if you used the example in step 2)
5. Then run `php artisan migrate` **NB:** You will need version 7.1+ of php in order to use artisan
6. Finally install all necessary node modules by using `npm install`; followed by `npm run dev` to compile assets