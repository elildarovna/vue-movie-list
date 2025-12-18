<template>
  <div class="movie-item" :class="{ watched: movie.watched }">
    <div class="movie-info">
      <h3 class="movie-title">{{ movie.title }}</h3>
      <p class="movie-year">Год: {{ movie.year }}</p>
      <p class="movie-genre">Жанр: {{ movie.genre }}</p>
      <p class="movie-rating">
        Рейтинг:
        <span :class="ratingClass">{{ movie.rating }}/10</span>
      </p>
    </div>

    <div class="movie-actions">
      <button
          v-if="!movie.watched"
          @click="$emit('watched', movie.id)"
          class="btn btn-success"
      >
        ✅ Отметить просмотренным
      </button>
      <span v-else class="watched-badge">Просмотрено</span>

      <button @click="$emit('delete', movie.id)" class="btn btn-danger">
        ❌ Удалить
      </button>

      <button
          @click="$emit('toggle-favorite', movie.id)"
          class="btn-favorite"
          :style="{ color: movie.favorite ? '#ff6b6b' : '#ccc' }"
      >
        {{ movie.favorite ? '★' : '☆' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MovieItem',
  props: {
    movie: {
      type: Object,
      required: true
    }
  },
  computed: {
    ratingClass() {
      if (this.movie.rating >= 8) return 'high-rating'
      if (this.movie.rating >= 6) return 'medium-rating'
      return 'low-rating'
    }
  }
}
</script>

<style scoped>
.movie-item {
  background: white;
  border-radius: 10px;
  padding: 20px;
  margin-bottom: 15px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-left: 5px solid #3498db;
}

.movie-item.watched {
  background-color: #f8f9fa;
  opacity: 0.9;
}

.movie-info {
  flex: 1;
}

.movie-title {
  margin: 0 0 10px 0;
  color: #2c3e50;
  font-size: 20px;
}

.movie-year, .movie-genre {
  margin: 5px 0;
  color: #7f8c8d;
}

.movie-rating {
  margin: 10px 0 0 0;
  font-weight: bold;
}

.high-rating {
  color: #27ae60;
}

.medium-rating {
  color: #f39c12;
}

.low-rating {
  color: #e74c3c;
}

.movie-actions {
  display: flex;
  gap: 15px;
  align-items: center;
}

.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
}

.btn-success {
  background-color: #27ae60;
  color: white;
}

.btn-danger {
  background-color: #e74c3c;
  color: white;
}

.btn-favorite {
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  padding: 0;
}

.watched-badge {
  background-color: #27ae60;
  color: white;
  padding: 8px 16px;
  border-radius: 5px;
  font-weight: bold;
}
</style>