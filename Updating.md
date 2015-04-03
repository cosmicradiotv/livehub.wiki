* **Reccomended:** Make sure there are no active streams going on at the time
* Stop any queue listeners/long running processes
* `php artisan down`
* `git pull`
* Update dependencies:
	* `composer install`
	* `npm install`
	* `bower install`
* Migrate the database `php artisan migrate`
* Update assets `gulp build:production`
* Optimize `php artisan optimize`
* `php artisan up`