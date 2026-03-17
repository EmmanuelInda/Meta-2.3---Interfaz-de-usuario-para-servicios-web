<template>
  <v-overlay :model-value="loading" class="align-center justify-center" persistent>
    <v-progress-circular
      color="info"
      indeterminate
      size="64"
    ></v-progress-circular>
  </v-overlay>
</template>

<script setup>
defineProps({
  loading: {
    type: Boolean,
    required: true
  }
})
</script>
