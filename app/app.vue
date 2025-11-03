<template>
  <div class="container">
    <h1>🎶 Canciones Populares</h1>

    <ul v-if="tracks && tracks.data">
      <li v-for="track in tracks.data" :key="track.id">
        <NuxtLink :to="`../pages/tracks/${tracks.id}`">
          <img :src="track.album.cover_small" alt="cover" />
          {{ track.title }} — {{ track.artist.name }}
        </NuxtLink>
      </li>
    </ul>

    <p v-else>Cargando canciones...</p>
  </div>
</template>

<script setup>
// SSR incluido automáticamente
const { data: tracks } = await useAsyncData('tracks', () =>
  $fetch('https://api.deezer.com/chart/0/tracks')
)
</script>

<style scoped>
.container {
  max-width: 700px;
  margin: 2rem auto;
  font-family: 'Arial', sans-serif;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  margin: 1rem 0;
  display: flex;
  align-items: center;
  gap: 10px;
}
img {
  border-radius: 4px;
  width: 50px;
  height: 50px;
  object-fit: cover;
}
a {
  text-decoration: none;
  color: #333;
  font-weight: bold;
}
a:hover {
  color: #007acc;
}
</style>
