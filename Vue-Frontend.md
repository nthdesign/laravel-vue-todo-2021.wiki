# Install Vue 
* Run npm install.
  ```bash
  ./vendor/bin/sail npm install
  ```
* Install Vue via npm.
  ```bash
  ./vendor/bin/sail npm install vue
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