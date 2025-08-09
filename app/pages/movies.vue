<template>
  <div class="container mx-auto px-4 py-8">
    <div class="flex justify-between items-center mb-8">
      <h2 class="text-3xl font-bold text-white">Phim Lẻ</h2>
      <div class="flex space-x-4">
        <select
          class="bg-gray-700 dark:bg-gray-600 text-white px-4 py-2 rounded-lg"
        >
          <option value="">Tất cả thể loại</option>
          <option value="action">Hành động</option>
          <option value="romance">Tình cảm</option>
          <option value="comedy">Hài hước</option>
          <option value="thriller">Kinh dị</option>
        </select>
        <select
          class="bg-gray-700 dark:bg-gray-600 text-white px-4 py-2 rounded-lg"
        >
          <option value="">Tất cả quốc gia</option>
          <option value="us">🇺🇸 Mỹ</option>
          <option value="kr">🇰🇷 Hàn Quốc</option>
          <option value="cn">🇨🇳 Trung Quốc</option>
          <option value="vn">🇻🇳 Việt Nam</option>
        </select>
      </div>
    </div>
    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-6">
      <MovieCard
        v-for="i in 6"
        :key="i"
        :id="i"
        poster="https://placehold.co/200x300"
        title="Demo Movie"
        :year="2024"
        :rating="5"
        genre="Hành động"
        country="🇺🇸"
      />
    </div>
  </div>
</template>
<script setup>
import MovieCard from "../components/MovieCard.vue";
</script>
