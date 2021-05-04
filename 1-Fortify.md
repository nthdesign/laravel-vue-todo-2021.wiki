# Fortify

We'll use Laravel Fortify to implement backend authentication features like login, registration, password reset, and email verification. Documentation for Fortify can be found here: https://laravel.com/docs/8.x/fortify#what-is-fortify.

* Install Fortify using Composer.
  ```bash
  ./vendor/bin/sail composer require laravel/fortify
  ```
* Publish Fortify's resources.
  ```bash
  ./vendor/bin/sail php artisan vendor:publish --provider="Laravel\Fortify\FortifyServiceProvider"
  ```
* Migrate the database.
  ```bash
  ./vendor/bin/sail php artisan migrate
  ```
* Register the Fortify service provider in `config/app.php`. Add the following under the _Package Service Providers_ comment block.
  ```php
  /*
   * Package Service Providers...
   */
  App\Providers\FortifyServiceProvider::class,
  ```
* In `config/fortify.php`, comment out the Fortify features that we will not be implementing. Your _features_ array should look like this:
  ```php
  'features' => [
      Features::registration(),
      Features::resetPasswords(),
      Features::emailVerification(),
      /*
      Features::updateProfileInformation(),
      Features::updatePasswords(),
      Features::twoFactorAuthentication([
          'confirmPassword' => true,
      ]),
      */
  ],
  ```
* Since we will not be using Blade templates, and only implementing Fortify via an API, we will also update the `views` configuration variable in `config/fortify.php`.
  ```php
  'views' => false,
  ```
  
## Is it working?
Well, we actually can't test that yet! If we try to access any of our routes, like the register route, we will trigger CSRF errors. Next, we need to install and configure Laravel Sanctum! 