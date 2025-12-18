<template>
  <div class="home-page">
    <div class="container">
      <AddMovie @add-movie="addMovie" />
      <MovieList
          :movies="movies"
          @update-watched="updateWatchedStatus"
          @delete-movie="deleteMovie"
          @toggle-favorite="toggleFavorite"
      />
    </div>
  </div>
</template>

<script>
import AddMovie from '../components/AddMovie.vue'
import MovieList from '../components/MovieList.vue'

export default {
  name: 'HomePage',
  components: {
    AddMovie,
    MovieList
  },
  data() {
    return {
      movies: [
        {
          id: 1,
          title: 'Начало',
          year: 2010,
          genre: 'фантастика',
          rating: 8.8,
          watched: true,
          favorite: true
        },
        {
          id: 2,
          title: 'Побег из Шоушенка',
          year: 1994,
          genre: 'драма',
          rating: 9.3,
          watched: true,
          favorite: true
        },
        {
          id: 3,
          title: 'Криминальное чтиво',
          year: 1994,
          genre: 'триллер',
          rating: 8.9,
          watched: false,
          favorite: false
        }
      ]
    }
  },
  methods: {
    addMovie(movie) {
      this.movies.push(movie)
    },

    updateWatchedStatus(movieId) {
      const movie = this.movies.find(m => m.id === movieId)
      if (movie) {
        movie.watched = !movie.watched
      }
    },

    deleteMovie(movieId) {
      if (confirm('Удалить этот фильм?')) {
        this.movies = this.movies.filter(m => m.id !== movieId)
      }
    },

    toggleFavorite(movieId) {
      const movie = this.movies.find(m => m.id === movieId)
      if (movie) {
        movie.favorite = !movie.favorite
      }
    }
  }
}
</script>

<style scoped>
.home-page {
  min-height: calc(100vh - 140px);
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr;
  gap: 30px;
  padding: 20px;
}

@media (min-width: 992px) {
  .container {
    grid-template-columns: 350px 1fr;
  }
}
</style>