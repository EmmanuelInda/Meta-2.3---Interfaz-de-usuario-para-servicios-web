<template>
  <v-dialog v-model="isOpen" max-width="850" persistent>
    <v-card color="grey-darken-4">
      <v-card-title class="d-flex justify-space-between align-center py-4 px-6">
        <span class="text-h5 font-weight-bold">{{ movie.Title }}</span>
        <v-btn icon="mdi-close" variant="text" @click="close"></v-btn>
      </v-card-title>
      <v-card-text class="px-6 pb-6">
        <v-row>
          <v-col cols="12" md="4">
            <v-img
              :src="movie.Poster !== 'N/A' ? movie.Poster : 'https://via.placeholder.com/300x450?text=Sin+Imagen'"
              cover
              rounded
            ></v-img>
          </v-col>
          <v-col cols="12" md="8">
            <v-list bg-color="transparent" density="compact">
              <v-list-item prepend-icon="mdi-calendar">
                <v-list-item-title class="text-caption text-grey">Año</v-list-item-title>
                <v-list-item-subtitle class="text-body-1 text-white opacity-100">{{ movie.Year }}</v-list-item-subtitle>
              </v-list-item>
              <v-list-item prepend-icon="mdi-clock-outline">
                <v-list-item-title class="text-caption text-grey">Duración</v-list-item-title>
                <v-list-item-subtitle class="text-body-1 text-white opacity-100">{{ movie.Runtime }}</v-list-item-subtitle>
              </v-list-item>
              <v-list-item prepend-icon="mdi-star">
                <v-list-item-title class="text-caption text-grey">Calificación</v-list-item-title>
                <v-list-item-subtitle class="text-body-1 text-white opacity-100">{{ movie.imdbRating }}/10</v-list-item-subtitle>
              </v-list-item>
              <v-list-item prepend-icon="mdi-account-group">
                <v-list-item-title class="text-caption text-grey">Género</v-list-item-title>
                <v-list-item-subtitle class="text-body-1 text-white opacity-100">{{ movie.Genre }}</v-list-item-subtitle>
              </v-list-item>
              <v-list-item prepend-icon="mdi-account">
                <v-list-item-title class="text-caption text-grey">Director</v-list-item-title>
                <v-list-item-subtitle class="text-body-1 text-white opacity-100">{{ movie.Director }}</v-list-item-subtitle>
              </v-list-item>
              <v-list-item prepend-icon="mdi-account-multiple">
                <v-list-item-title class="text-caption text-grey">Actores</v-list-item-title>
                <v-list-item-subtitle class="text-body-1 text-white opacity-100">{{ movie.Actors }}</v-list-item-subtitle>
              </v-list-item>
            </v-list>
            <div class="mt-4 px-4">
              <div class="text-body-1 mb-2">Sinopsis:</div>
              <p class="text-body-2 text-grey-lighten-1">{{ movie.Plot }}</p>
            </div>
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>
  </v-dialog>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  movie: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['close-details'])
const isOpen = ref(false)

onMounted(() => {
  isOpen.value = true
})

onUnmounted(() => {
  isOpen.value = false
})

const close = () => {
  emit('close-details')
}
</script>
