<template>
  <header class="bg-gray-800 dark:bg-gray-900 shadow-lg sticky top-0 z-50">
    <div class="container mx-auto px-4">
      <div class="flex items-center justify-between h-16">
        <div class="flex items-center space-x-8">
          <h1 class="text-2xl font-bold text-blue-400">🎬 Rổ Phim</h1>
          <nav class="hidden md:flex space-x-6">
            <NuxtLink
              to="/"
              class="nav-link text-gray-300 hover:text-white transition-colors"
              >Trang Chủ</NuxtLink
            >
            <NuxtLink
              to="/movies"
              class="nav-link text-gray-300 hover:text-white transition-colors"
              >Phim Lẻ</NuxtLink
            >
            <NuxtLink
              to="/series"
              class="nav-link text-gray-300 hover:text-white transition-colors"
              >Phim Bộ</NuxtLink
            >
            <NuxtLink
              to="/cinema"
              class="nav-link text-gray-300 hover:text-white transition-colors"
              >Phim Chiếu Rạp</NuxtLink
            >
            <NuxtLink
              to="/favorites"
              class="nav-link text-gray-300 hover:text-white transition-colors"
              >Yêu Thích</NuxtLink
            >
          </nav>
        </div>
        <div class="flex items-center space-x-4">
          <div class="relative">
            <input
              type="text"
              placeholder="Tìm kiếm phim..."
              class="bg-gray-700 dark:bg-gray-800 text-white px-4 py-2 rounded-lg w-64 focus:outline-none focus:ring-2 focus:ring-blue-500"
            />
            <button
              class="absolute right-2 top-2 text-gray-400 hover:text-white"
            >
              🔍
            </button>
          </div>
          <DarkModeToggle />
        </div>
      </div>
    </div>
  </header>
</template>
<script setup>
import DarkModeToggle from "./DarkModeToggle.vue";
</script>
