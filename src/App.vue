<template>
  <v-app theme="dark">
    <v-app-bar color="grey-darken-4" elevation="2">
      <v-app-bar-title>Buscador de Películas</v-app-bar-title>
      <v-spacer></v-spacer>
      <v-btn to="/" variant="text">Inicio</v-btn>
      <v-btn to="/about" variant="text">About</v-btn>
    </v-app-bar>
    <v-main>
      <router-view></router-view>
    </v-main>
  </v-app>
</template>

<script setup>
</script>
