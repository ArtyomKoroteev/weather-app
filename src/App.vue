<script setup lang="ts">
// App component with router
</script>

<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link>
      <router-link to="/about">About</router-link>
    </nav>
    <router-view />
  </div>
</template>

<style scoped>
nav {
  padding: 1rem;
  background: #f5f5f5;
}

nav a {
  margin-right: 1rem;
  padding: 0.5rem 1rem;
  text-decoration: none;
  border-radius: 4px;
}

nav a:hover {
  background: #e0e0e0;
}

nav a.router-link-active {
  background: #007bff;
  color: white;
}
</style>
