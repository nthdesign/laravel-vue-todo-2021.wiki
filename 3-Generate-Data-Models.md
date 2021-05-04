# Generate Data Models
* Use Artisan to generate a model to hold our to-do list tasks.
  ```bash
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
  ```bash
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