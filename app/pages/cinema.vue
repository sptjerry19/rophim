<template>
  <div class="container mx-auto px-4 py-8">
    <h2 class="text-3xl font-bold mb-8 text-white">Phim Chiếu Rạp</h2>
    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-6">
      <MovieCard
        v-for="i in 6"
        :key="i"
        :id="i"
        poster="https://placehold.co/200x300"
        title="Demo Cinema"
        :year="2024"
        :rating="5"
        genre="Hài hước"
        country="🇻🇳"
      />
    </div>
  </div>
</template>
<script setup>
import MovieCard from "../components/MovieCard.vue";
</script>
