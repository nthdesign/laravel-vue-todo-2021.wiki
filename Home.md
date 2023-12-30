This document describes how to build a simple to-do list application using Laravel 10 and Vue.js 3. With the help of Laravel Sail, we'll be using Docker for development. The steps here are based on the **Todo List App with Laravel and Vue.js** Youtube tutorial by Scrypster. https://youtu.be/UHSipe7pSac

# Pre-Requisites

* You must already have Docker Desktop installed.

# Initialize the Laravel Project

* On your development computer, navigate to the parent directory inside which you'd like your project directory to live. For instance, I'd like my project directory to be _~/username/project-repositories/laravel-vue-todo-2021_. So, I'll do the following:
  ```bash
  cd ~/username/project-repositories/
  ```
* Run the following command to create a new Laravel project in the _laravel-vue-todo-2021_ directory. In this example, we're using a new (February 2021) feature of the Laravel build tool which allows us to specify which components we'd like to use with our project. I'm choosing to use _MySQL, Redis, MeiliSearch, and Selenium_.
  ```bash
  curl -s "https://laravel.build/laravel-vue-todo-2021?with=mysql,redis,meilisearch,selenium" | bash
  ```
* We're almost ready to "spin up" our Docker containers to launch this project. But, first, we should set some configuration variables. In the `.env` file enter a value for `DB_PASSWORD`. The first time the MySQL Docker container is run, it will use this value as the database's default password.
* Navigate into the new `laravel-vue-todo-2021` directory and use Laravel Sail to start the required Docker containers to run our project locally. In this example, Laravel Sail is acting as an alias for _docker-compose_, but it does much more than that!
  ```bash
  cd laravel-vue-todo-2021
  ./vendor/bin/sail up -d
  ```

## Is It Working?
Now would be a good time to prove to yourself that your new Laravel site is working!
* Open a web browser and navigate to http://localhost/. You should see the default Laravel project page.
* You'll find that the `sail` command does many things! For instance, it makes it easy to use the CLI tools inside your running Docker containers. From the terminal, navigate to your project folder and run the following command. You should then see the MySQL CLI interface. You can type `exit` and press enter to close the MySQL CLI interface. 
  ```bash
  ./vendor/bin/sail mysql
  ```

