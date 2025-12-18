<template>
  <div class="about-page">
    <div class="container">
      <h1>📖 О проекте "Мой Киносписок"</h1>

      <div class="section">
        <h2>🎯 Цель проекта</h2>
        <p>
          Это учебное SPA-приложение создано для демонстрации возможностей Vue.js 3.
          Проект позволяет управлять списком фильмов: добавлять, редактировать, удалять.
        </p>
      </div>

      <div class="section">
        <h2>🚀 Используемые технологии</h2>
        <div class="tech-list">
          <div class="tech-item">
            <h3>Vue.js 3</h3>
            <ul>
              <li>Composition API</li>
              <li>Реактивность</li>
              <li>Компонентный подход</li>
            </ul>
          </div>

          <div class="tech-item">
            <h3>Vue Router 4</h3>
            <ul>
              <li>SPA навигация</li>
              <li>Динамические маршруты</li>
              <li>Навигационные хуки</li>
            </ul>
          </div>

          <div class="tech-item">
            <h3>Vite</h3>
            <ul>
              <li>Быстрая сборка</li>
              <li>Горячая перезагрузка</li>
              <li>Оптимизация</li>
            </ul>
          </div>
        </div>
      </div>

      <div class="section">
        <h2>📝 Функциональность</h2>
        <ul class="features">
          <li>✅ Добавление фильмов с полной информацией</li>
          <li>✅ Отметка фильмов как просмотренных</li>
          <li>✅ Рейтинг фильмов от 1 до 10</li>
          <li>✅ Фильтрация по статусу просмотра</li>
          <li>✅ Удаление фильмов</li>
          <li>✅ Добавление в избранное</li>
          <li>✅ Статистика и аналитика</li>
        </ul>
      </div>

      <div class="section author">
        <h2>👨‍💻 Разработчик</h2>
        <p>Студент курса по Vue.js</p>
        <p>Проект создан в рамках учебного задания</p>
        <p class="contact">📧 Email: student@example.com</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AboutPage'
}
</script>

<style scoped>
.about-page {
  min-height: calc(100vh - 140px);
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 30px 0;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 30px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
  font-size: 28px;
}

.section {
  margin-bottom: 30px;
}

.section h2 {
  color: #3498db;
  border-bottom: 2px solid #3498db;
  padding-bottom: 10px;
  margin-bottom: 15px;
}

.section p {
  line-height: 1.6;
  color: #34495e;
  font-size: 16px;
}

.tech-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin-top: 15px;
}

.tech-item {
  background: #f8f9fa;
  padding: 20px;
  border-radius: 10px;
  border-left: 5px solid #3498db;
}

.tech-item h3 {
  color: #2c3e50;
  margin-top: 0;
}

.tech-item ul {
  padding-left: 20px;
  margin-bottom: 0;
}

.tech-item li {
  margin-bottom: 5px;
  color: #2c3e50;
}

.features {
  padding-left: 20px;
}

.features li {
  margin-bottom: 10px;
  font-size: 16px;
  color: #2c3e50;
}

.author {
  text-align: center;
  background: linear-gradient(135deg, #e3f2fd 0%, #f3e5f5 100%);
  padding: 20px;
  border-radius: 10px;
}

.contact {
  font-size: 18px;
  font-weight: bold;
  color: #9b59b6;
  background: white;
  padding: 10px 20px;
  border-radius: 5px;
  display: inline-block;
  margin-top: 10px;
}
</style>