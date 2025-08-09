<template>
  <div class="container mx-auto px-4 py-8">
    <h2 class="text-3xl font-bold mb-8 text-white">Phim Yêu Thích</h2>
    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-6">
      <MovieCard
        v-for="i in 0"
        :key="i"
        :id="i"
        poster="https://placehold.co/200x300"
        title="Demo Favorite"
        :year="2024"
        :rating="5"
        genre="Tình cảm"
        country="🇯🇵"
      />
      <div v-if="false" class="text-center text-gray-400 col-span-full py-12">
        <div class="text-6xl mb-4">💔</div>
        <p class="text-xl">Chưa có phim yêu thích nào</p>
        <p class="text-sm mt-2">
          Nhấn vào ❤️ trên phim để thêm vào danh sách yêu thích
        </p>
      </div>
    </div>
  </div>
</template>
<script setup>
import MovieCard from "../components/MovieCard.vue";
</script>
