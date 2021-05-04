# Install Vue 

There is a fantastic related tutorial here: https://dev.to/37shadesofgrey/setting-up-vue-in-laravel-8-580m

* Run npm install.
  ```bash
  ./vendor/bin/sail npm install
  ```
* Install Vue via npm.
  ```bash
  ./vendor/bin/sail npm install vue
  ./vendor/bin/sail npm install vue-template-compiler vue-loader --save-dev
  ```

# Add app.vue
* Create the `/resources/js/vue/` directory.
* Create `/resources/js/vue/app.vue`:
  ```
  <template>
    <div>
      Hello!
    </div>
  </template>

  <script>
    export default {
    }
  </script>
  ```
* Add the following to `/resources/js/app.js`:
  ```
  import Vue from 'vue'
  import App from './vue/app'

  const app = new Vue({
    el: '#app',
    components: { App }
  });
  ```
* Open `/resources/views/welcome.blade.php` and modify it as follows:
  ```
  <!DOCTYPE html>
  <html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>Laravel</title>

        <!-- Fonts -->
        <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">

    </head>
    <body class="antialiased">
        <div id="app">
            <app></app>
        </div>
    </body>
    <script src="{{ mix('js/app.js') }}"></script>
  </html>
  ```
* We want to do npm "hot reloads," so we'll need to do the following:
  ```
  ./vendor/bin/sail npm run hot
  ```