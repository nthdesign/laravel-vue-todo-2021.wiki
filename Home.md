This document describes how to build a simple to-do list application using Laravel 8, Vue.js 3. With the help of Laravel Sail, we'll be using Docker for development. The steps here are based on the **Todo List App with Laravel and Vue.js** Youtube tutorial by Scrypster. https://youtu.be/UHSipe7pSac

# Pre-Requisites

* You must already have Docker Desktop installed.

# Initialize the Laravel Project

* On your development computer, navigate to the parent directory inside which you'd like your project directory to live. For instance, I'd like my project directory to be _~/username/project-repositories/laravel-vue-todo-2021_. So, I'll do the following:
  ```
  cd ~/username/project-repositories/
  ```
* Run the following command to create a new Laravel project in the _laravel-vue-todo-2021_ directory. In this example, we're using a new (February 2021) feature of the Laravel build tool which allows us to specify which components we'd like to use with our project. I'm choosing to use _MySQL, Redis, MeiliSearch, and Selenium_.
  ```
  curl -s "https://laravel.build/laravel-vue-todo-2021?with=mysql,redis,meilisearch,selenium" | bash
  ```
* We're almost ready to "spin up" our Docker containers to launch this project. But, first, we should set some configuration variables. In the `.env` file enter a value for `DB_PASSWORD`. The first time the MySQL Docker container is run, it will use this value as the database's default password.
* Navigate into the new `laravel-vue-todo-2021` directory and use Laravel Sail to start the required Docker containers to run our project locally. In this example, Laravel Sail is acting as an alias for _docker-compose_, but it does much more than that!
  ```
  cd laravel-vue-todo-2021
  ./vendor/bin/sail up -d
  ```

## Is It Working?
Now would be a good time to prove to yourself that your new Laravel site is working!
* Open a web browser and navigate to http://localhost/. You should see the default Laravel project page.
* You'll find that the `sail` command does many things! For instance, it makes it easy to use the CLI tools inside your running Docker containers. From the terminal, navigate to your project folder and run the following command. You should then see the MySQL CLI interface. You can type `exit` and press enter to close the MySQL CLI interface. 
  ```
  ./vendor/bin/sail mysql
  ```

# Generate Data Models
* Use Artisan to generate a model to hold our to-do list tasks.
  ```
  ./vendor/bin/sail artisan make:model Task --migration
  ```
* We'll add some columns by adding them to the migration for the model. In your IDE, open `database/migrations` and open the file that ends in `create_tasks_table.php`. Add the _label_, _completed_, and _dateTimeCompleted_ definitions to the `CreateTasksTable::up()` method as shown below:
  ```php
  public function up()
  {
      Schema::create('tasks', function (Blueprint $table) {
          $table->id();
          $table->string('label');
          $table->boolean('completed')->default(false);
          $table->timestamp('dateTimeCompleted')->nullable();
          $table->timestamps();
      });
  }
  ```
* At this point, no changes have been made to the MySQL database. To "apply" our changes, we'll run Artisan's migrate command from the terminal:
  ```
  ./vendor/bin/sail artisan migrate
  ```

# Generate HTTP Controllers
* Use Artisan to generate a TaskController for us. Notice that we are passing the `--api` argument. When our TaskController is created, it will include only those methods which pertain to an API, namely `index()`, `store()`, `show()`, `update()`, and `delete()`. https://laravel.com/docs/8.x/controllers#api-resource-routes
  ```
  ./vendor/bin/sail artisan make:controller TaskController --api
  ```
* Add the following route definition to `routes/api.php`. Make sure to alias the `App\Http\Controllers\TaskController` with a `use` statement at the top of the file. The apiResource method shown below will define the following routes automatically: `/tasks (get)`, `/tasks/{$id} (get)`, `/tasks (post)`, `/tasks/{$id} (delete)`, and `/tasks/{$id} (put)`.
  ```php
  Route::apiResource('tasks', TaskController::class);
  ```
* We'll need to implement several of the methods in `app/Http/Controllers/TaskController.php`.
  * At the top of the file, add the following two namespace aliases:
    ```php
    use App\Models\Task;
    use Illuminate\Support\Carbon;
    ````
  * Implement the `index()` method:
    ```php
    public function index()
    {
        return Task::orderBy('created_at', 'DESC')->get();
    }
    ```
  * Implement the `store()` method:
    ```php
    public function store(Request $request)
    {
        $newTask = new Task;
        $newTask->label = $request->task['label'];
        $newTask->save();

        return $newTask;
    }
    ```
  * Implement the `update()` method:
    ```php
    public function update(Request $request, $id)
    {
        $existingTask = Task::find($id);
        if ($existingTask) {
            $existingTask->completed = $request->task['completed'] ? true : false;
            $existingTask->dateTimeCompleted = $request->task['completed'] ? Carbon::now() : null;
            $existingTask->save();
            return $existingTask;
        }

        return "Task not found.";
    }
    ```
  * Implement the `destroy()` method:
    ```php
    public function destroy($id)
    {
        $existingTask = Task::find($id);

        if ($existingTask) {
            $existingTask->delete();
            return "Task successfully deleted.";
        }

        return "Task not found.";
    }
    ```