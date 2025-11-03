<template>
  <div class="container">
    <NuxtLink to="/">← Volver</NuxtLink>

    <div v-if="track">
      <img :src="track.album.cover_big" alt="cover" class="cover" />
      <h1>{{ track.title }}</h1>
      <h3>🎙️ {{ track.artist.name }}</h3>
      <audio controls :src="track.preview"></audio>
      <p>Álbum: {{ track.album.title }}</p>
      <p>Duración: {{ (track.duration / 60).toFixed(2) }} min</p>
    </div>

    <p v-else>Cargando canción...</p>
  </div>
</template>

<script setup>
const route = useRoute()

// SSR incluido: carga datos del servidor
const { data: track } = await useAsyncData(`track-${route.params.id}`, () =>
  $fetch(`https://api.deezer.com/track/${route.params.id}`)
)

// SEO dinámico
useHead({
  title: track.value ? `${track.value.title} - ${track.value.artist.name}` : 'Canción',
  meta: [
    {
      name: 'description',
      content: track.value
        ? `Escucha ${track.value.title} de ${track.value.artist.name}`
        : 'Canción de música renderizada con SSR',
    },
  ],
})
</script>

<style scoped>
.container {
  max-width: 700px;
  margin: 2rem auto;
  font-family: 'Arial', sans-serif;
  text-align: center;
}
.cover {
  border-radius: 8px;
  width: 300px;
  margin-bottom: 1rem;
}
audio {
  margin: 1rem 0;
  width: 100%;
}
</style>
