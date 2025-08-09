<template>
  <div
    class="movie-card bg-gray-800 dark:bg-gray-700 rounded-lg overflow-hidden cursor-pointer"
  >
    <div class="relative">
      <img :src="poster" :alt="title" class="w-full h-64 object-cover" />
      <div class="absolute top-2 right-2">
        <button
          class="favorite-btn bg-black/50 hover:bg-black/70 p-2 rounded-full"
        >
          🤍
        </button>
      </div>
      <div class="absolute bottom-2 left-2">
        <span class="bg-black/70 px-2 py-1 rounded text-xs">{{ country }}</span>
      </div>
    </div>
    <NuxtLink :to="`/movie/${id}`" class="p-4">
      <h4 class="font-semibold mb-2 truncate text-white">{{ title }}</h4>
      <div class="flex items-center justify-between text-sm text-gray-400">
        <span>{{ year }}</span>
        <div class="rating-stars">
          {{ "★".repeat(rating) + "☆".repeat(5 - rating) }}
        </div>
      </div>
      <div class="mt-2">
        <span class="genre-tag px-2 py-1 rounded-full text-xs">{{
          genre
        }}</span>
      </div>
    </NuxtLink>
  </div>
</template>
<script setup>
import { NuxtLink } from "#components";

defineProps({
  id: String,
  poster: String,
  title: String,
  year: [String, Number],
  rating: Number,
  genre: String,
  country: String,
});
</script>
