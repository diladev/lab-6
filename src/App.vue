<template>
  <div class="app">
    <nav class="nav">
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
    </nav>
    <RouterView />
  </div>
</template>

<style scoped>
.app {
  padding: 16px;
}

.nav {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
}
</style>