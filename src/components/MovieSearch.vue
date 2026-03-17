<template>
  <v-card class="pa-4">
    <v-card-title class="d-flex align-center pb-4">
      <v-icon icon="mdi-magnify" class="mr-2"></v-icon>
      Buscar Películas
    </v-card-title>
    <v-card-text>
      <v-form @submit.prevent="submitSearch">
        <v-text-field
          v-model="form.query"
          label="Título de la película"
          required
          variant="outlined"
          density="compact"
          class="mb-2"
        ></v-text-field>
        <v-select
          v-model="form.type"
          :items="tipos"
          item-title="text"
          item-value="value"
          label="Tipo"
          variant="outlined"
          density="compact"
          class="mb-2"
        ></v-select>
        <v-text-field
          v-model="form.year"
          label="Año"
          variant="outlined"
          density="compact"
          class="mb-4"
          type="number"
        ></v-text-field>
        <v-btn
          type="submit"
          color="info"
          block
          class="mb-3"
          prepend-icon="mdi-magnify"
        >
          BUSCAR
        </v-btn>
        <v-btn
          variant="outlined"
          color="error"
          block
          @click="clearSearch"
          prepend-icon="mdi-close"
        >
          LIMPIAR
        </v-btn>
      </v-form>
    </v-card-text>
  </v-card>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const emit = defineEmits(['search-movies', 'clear-results'])

const form = ref({
  query: '',
  type: 'movie',
  year: ''
})

const tipos = [
  { text: 'Película', value: 'movie' },
  { text: 'Serie', value: 'series' },
  { text: 'Episodio', value: 'episode' }
]

onMounted(() => {
  form.value.query = 'matrix'
  emit('search-movies', form.value)
})

const submitSearch = () => {
  if (!form.value.query) return
  emit('search-movies', form.value)
}

const clearSearch = () => {
  form.value = { query: '', type: 'movie', year: '' }
  emit('clear-results')
}
</script>
