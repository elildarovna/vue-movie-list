<template>
  <div class="movie-list">
    <div class="controls">
      <div class="filters">
        <button
            @click="filter = 'all'"
            :class="{ active: filter === 'all' }"
            class="filter-btn"
        >
          Все фильмы ({{ allMoviesCount }})
        </button>
        <button
            @click="filter = 'watched'"
            :class="{ active: filter === 'watched' }"
            class="filter-btn"
        >
          Просмотренные ({{ watchedMoviesCount }})
        </button>
        <button
            @click="filter = 'unwatched'"
            :class="{ active: filter === 'unwatched' }"
            class="filter-btn"
        >
          Непросмотренные ({{ unwatchedMoviesCount }})
        </button>
      </div>
    </div>

    <div v-if="filteredMovies.length === 0" class="empty-list">
      <p>😔 Нет фильмов для отображения</p>
    </div>

    <div v-else>
      <MovieItem
          v-for="movie in filteredMovies"
          :key="movie.id"
          :movie="movie"
          @watched="$emit('update-watched', $event)"
          @delete="$emit('delete-movie', $event)"
          @toggle-favorite="$emit('toggle-favorite', $event)"
      />
    </div>

    <div class="stats">
      <p>📊 Средний рейтинг: {{ averageRating.toFixed(1) }}/10</p>
      <p>🏆 Лучший фильм: {{ bestMovie }}</p>
    </div>
  </div>
</template>

<script>
import MovieItem from './MovieItem.vue'

export default {
  name: 'MovieList',
  components: {
    MovieItem
  },
  props: {
    movies: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      filter: 'all'
    }
  },
  computed: {
    filteredMovies() {
      if (this.filter === 'watched') {
        return this.movies.filter(movie => movie.watched)
      } else if (this.filter === 'unwatched') {
        return this.movies.filter(movie => !movie.watched)
      }
      return this.movies
    },

    allMoviesCount() {
      return this.movies.length
    },

    watchedMoviesCount() {
      return this.movies.filter(m => m.watched).length
    },

    unwatchedMoviesCount() {
      return this.movies.filter(m => !m.watched).length
    },

    averageRating() {
      if (this.movies.length === 0) return 0
      const sum = this.movies.reduce((acc, movie) => acc + movie.rating, 0)
      return sum / this.movies.length
    },

    bestMovie() {
      if (this.movies.length === 0) return 'Нет фильмов'
      const best = this.movies.reduce((best, current) =>
          current.rating > best.rating ? current : best
      )
      return `${best.title} (${best.rating}/10)`
    }
  }
}
</script>

<style scoped>
.movie-list {
  max-width: 800px;
  margin: 0 auto;
}

.controls {
  margin-bottom: 20px;
}

.filters {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.filter-btn {
  padding: 10px 20px;
  border: 2px solid #667eea;
  background: white;
  color: #667eea;
  border-radius: 5px;
  cursor: pointer;
}

.filter-btn.active {
  background-color: #667eea;
  color: white;
  font-weight: bold;
}

.empty-list {
  text-align: center;
  padding: 40px;
  background: #f8f9fa;
  border-radius: 10px;
  color: #7f8c8d;
}

.stats {
  margin-top: 20px;
  padding: 15px;
  background: #e3f2fd;
  border-radius: 10px;
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 15px;
}

.stats p {
  margin: 0;
  font-weight: bold;
  color: #1976d2;
}
</style>