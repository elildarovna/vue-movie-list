<template>
  <header class="header">
    <div class="logo">
      <h1>🎬 Мой Киносписок</h1>
    </div>
    <nav class="nav">
      <router-link to="/" class="nav-link">Главная</router-link>
      <router-link to="/about" class="nav-link">О проекте</router-link>
    </nav>
    <div class="stats">
      <span v-if="totalMovies">Всего фильмов: {{ totalMovies }}</span>
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    totalMovies: {
      type: Number,
      default: 0
    }
  }
}
</script>

<style scoped>
.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.logo h1 {
  margin: 0;
  font-size: 24px;
}

.nav {
  display: flex;
  gap: 20px;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-size: 18px;
  padding: 8px 16px;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.2);
}

.nav-link.router-link-active {
  background-color: rgba(255, 255, 255, 0.3);
  font-weight: bold;
}

.stats {
  font-size: 16px;
  opacity: 0.9;
}
</style>