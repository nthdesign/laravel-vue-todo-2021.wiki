# Sanctum

From the documentation:
> Laravel Sanctum provides a featherweight authentication system for SPAs (single page applications), mobile applications, and simple, token based APIs. Sanctum allows each user of your application to generate multiple API tokens for their account. These tokens may be granted abilities / scopes which specify which actions the tokens are allowed to perform.

Additional documentation may be found here: https://laravel.com/docs/10.x/sanctum

The best Sanctum tutorial I've found is: https://blog.codecourse.com/setting-up-laravel-sanctum-airlock-for-spa-authentication-with-vue/

New versions of Laravel (confirmed for v10+) come with Sanctum pre-installed. If you are using one of these versions of Laravel, you can skip the following three bullets and go directly to the API middleware step.

* Install Laravel Sanctum using Composer.
  ```bash
  ./vendor/bin/sail composer require laravel/sanctum
  ```
* Publish the Sanctum configuration and migration files using Artisan.
  ```bash
  ./vendor/bin/sail php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
  ```
* Run the database migration.
  ```bash
  ./vendor/bin/sail php artisan migrate
  ```
  * Add the _EnsureFrontendRequestsAreStateful_ middleware to `app/Http/Kernel.php` to ensure that requests made to our API can make use of session cookies.
    ```php
    protected $middlewareGroups = [
        'api' => [
          \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
          \Illuminate\Routing\Middleware\ThrottleRequests::class.':api',
          \Illuminate\Routing\Middleware\SubstituteBindings::class,
        ],
    ];
  ```
* Open the `.env` file and add the SANCTUM_STATEFUL_DOMAINS environment variable, which should be set to a comma-separated list of domains from which we'll accept authentication requests.
```bash
SANCTUM_STATEFUL_DOMAINS=localhost,127.0.0.1
```
* In the same `.env` file, set the SESSION_DRIVER to _cookie_.
  ```bash
  SESSION_DRIVER=cookie
  ```
  
* In `config/cors.php`, set _supports_credentials_ to _true_.
  ```php
  'supports_credentials' => true,
  ```

## Time to Test!

Because of the CSRF protections employed by Laravel Fortify and Sanctum, we cannot simply test endpoints like `/register` directly with an HTTP client. Instead, we'll need to set up a pre-request script in Postman to grab a new CSRF token before each request and populate an _X-XSRF-TOKEN_ header with it. This tutorial shows you how to configure Postman properly: https://blog.codecourse.com/laravel-sanctum-airlock-with-postman/