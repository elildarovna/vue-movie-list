<template>
  <div class="add-movie">
    <h2>➕ Добавить новый фильм</h2>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="title">Название фильма:</label>
        <input
            type="text"
            id="title"
            v-model="newMovie.title"
            required
            placeholder="Введите название"
            class="form-control"
        >
      </div>

      <div class="form-group">
        <label for="year">Год выпуска:</label>
        <input
            type="number"
            id="year"
            v-model.number="newMovie.year"
            required
            min="1900"
            max="2024"
            class="form-control"
        >
      </div>

      <div class="form-group">
        <label for="genre">Жанр:</label>
        <select id="genre" v-model="newMovie.genre" class="form-control">
          <option value="">Выберите жанр</option>
          <option value="драма">Драма</option>
          <option value="комедия">Комедия</option>
          <option value="боевик">Боевик</option>
          <option value="фантастика">Фантастика</option>
        </select>
      </div>

      <div class="form-group">
        <label for="rating">Рейтинг: {{ newMovie.rating }}/10</label>
        <input
            type="range"
            id="rating"
            v-model.number="newMovie.rating"
            min="1"
            max="10"
            class="slider"
        >
      </div>

      <div class="form-group checkbox">
        <label>
          <input type="checkbox" v-model="newMovie.watched">
          Уже просмотрен
        </label>
      </div>

      <div class="form-group checkbox">
        <label>
          <input type="checkbox" v-model="newMovie.favorite">
          Добавить в избранное
        </label>
      </div>

      <button type="submit" class="btn-submit">Добавить фильм</button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'AddMovie',
  data() {
    return {
      newMovie: {
        title: '',
        year: new Date().getFullYear(),
        genre: '',
        rating: 5,
        watched: false,
        favorite: false
      }
    }
  },
  methods: {
    handleSubmit() {
      if (!this.newMovie.title.trim()) {
        alert('Введите название фильма')
        return
      }

      if (!this.newMovie.genre) {
        alert('Выберите жанр')
        return
      }

      const movieToAdd = {
        ...this.newMovie,
        id: Date.now()
      }

      this.$emit('add-movie', movieToAdd)
      this.resetForm()
    },

    resetForm() {
      this.newMovie = {
        title: '',
        year: new Date().getFullYear(),
        genre: '',
        rating: 5,
        watched: false,
        favorite: false
      }
    }
  }
}
</script>

<style scoped>
.add-movie {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.add-movie h2 {
  margin-top: 0;
  color: #2c3e50;
  text-align: center;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #34495e;
}

.form-control {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 16px;
}

.slider {
  width: 100%;
  margin-top: 10px;
}

.checkbox {
  display: flex;
  align-items: center;
}

.checkbox label {
  display: flex;
  align-items: center;
  cursor: pointer;
  margin: 0;
}

.checkbox input {
  margin-right: 10px;
}

.btn-submit {
  width: 100%;
  padding: 12px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 10px;
}

.btn-submit:hover {
  opacity: 0.9;
}
</style>