# Router Guide

## How to Add a New Route

1. **Create a new view component** in `src/views/`:
   ```vue
   <!-- src/views/NewPage.vue -->
   <template>
     <div class="new-page">
       <h1>New Page</h1>
       <p>Content here</p>
     </div>
   </template>

   <script setup lang="ts">
   // Page logic here
   </script>

   <style scoped>
   .new-page {
     padding: 2rem;
   }
   </style>
   ```

2. **Import the component** in `src/router/index.ts`:
   ```ts
   import NewPage from '../views/NewPage.vue'
   ```

3. **Add the route** to the routes array:
   ```ts
   const routes = [
     // ... existing routes
     {
       path: '/new-page',
       name: 'NewPage',
       component: NewPage,
     },
   ]
   ```

4. **Add navigation link** in `App.vue` (optional):
   ```vue
   <router-link to="/new-page">New Page</router-link>
   ```

## Route Options

- `path`: URL path (e.g., `/users/:id`)
- `name`: Route name for programmatic navigation
- `component`: Vue component to render
- `meta`: Custom route metadata
- `beforeEnter`: Route-specific guard

## Navigation

- **Template**: `<router-link to="/path">Link</router-link>`
- **Script**: `router.push('/path')` or `router.push({ name: 'RouteName' })`
