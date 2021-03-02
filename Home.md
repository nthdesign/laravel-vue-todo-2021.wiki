This document describes how to build a simple to-do list application using Laravel 8, Vue.js 3. We'll be using Docker for development.

# Pre-Requisites

* You must already have Docker Desktop installed.

# Initialize the Laravel Project

* On your development computer, navigate to the parent directory inside which you'd like your project directory to live. For instance, I'd like my project directory to be _~/username/project-repositories/laravel-8-vue-3-todo_. So, I'll do the following:
  ```
  cd ~/username/project-repositories/
  ```
* Run the following command to create a new Laravel project in the _laravel-8-vue-3-todo_ directory. In this example, we're using a new (February 2021) feature of the Laravel build tool which allows us to specify which components we'd like to use with our project. I'm choosing to use _MySQL, Redis, MeiliSearch, and Selenium_.
  ```
  curl -s "https://laravel.build/laravel-8-vue-3-todo?with=mysql,redis,meilisearch,selenium" | bash
  ```
* Navigate into the new _laravel-8-vue-3-todo_ directory and use Laravel Sail to start the required Docker containers to run our project locally. In this example, Laravel Sail is acting as an alias for _docker-compose_, but it does much more than that!
  ```
  cd laravel-8-vue-3-todo
  ./vendor/bin/sail up -d
  ```