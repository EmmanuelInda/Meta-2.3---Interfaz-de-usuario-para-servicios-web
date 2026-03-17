<template>
  <div>
    <div class="text-subtitle-1 mb-4">Resultados ({{ movies.length }})</div>
    <v-row>
      <v-col
        v-for="movie in movies"
        :key="movie.imdbID"
        cols="12"
        sm="6"
        md="4"
        lg="3"
      >
        <v-card height="100%" class="d-flex flex-column" color="grey-darken-4">
          <v-img
            :src="movie.Poster !== 'N/A' ? movie.Poster : 'https://via.placeholder.com/300x450?text=Sin+Imagen'"
            height="300"
            cover
          ></v-img>
          <v-card-title class="text-subtitle-1 pb-0">{{ movie.Title }}</v-card-title>
          <v-card-subtitle class="pt-1">{{ movie.Year }} • {{ movie.Type }}</v-card-subtitle>
          <v-spacer></v-spacer>
          <v-card-actions>
            <v-btn
              color="info"
              variant="text"
              @click="selectMovie(movie.imdbID)"
            >
              VER DETALLES
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>

<script setup>
defineProps({
  movies: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['select-movie'])

const selectMovie = (id) => {
  emit('select-movie', id)
}
</script>
