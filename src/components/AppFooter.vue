<template>
  <footer class="footer">
    <div class="footer-content">
      <p>© 2024 Мой Киносписок. Все права защищены.</p>
      <p>Создано с ❤️ на Vue.js</p>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'AppFooter'
}
</script>

<style scoped>
.footer {
  background-color: #2d3748;
  color: white;
  padding: 20px;
  text-align: center;
  margin-top: auto;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
}

.footer p {
  margin: 5px 0;
  opacity: 0.8;
}
</style>