<template>
  <v-app>
    <v-app-bar
      app
      color="primary"
      dark
      elevation="2"
    >
      <v-app-bar-title>
        <v-icon icon="mdi-checkbox-marked-circle" class="mr-2"></v-icon>
        Moja Lista TODO
      </v-app-bar-title>
    </v-app-bar>

    <v-main>
      <slot />
    </v-main>
  </v-app>
</template>