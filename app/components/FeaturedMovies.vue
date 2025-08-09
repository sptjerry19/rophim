<template>
  <div class="container mx-auto px-4 py-12">
    <h3 class="text-2xl font-bold mb-8 text-white">Phim Mới Cập Nhật</h3>
    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-6">
      <!-- MovieCard sẽ được lặp ở đây sau -->
      <div
        class="movie-card bg-gray-800 dark:bg-gray-700 rounded-lg overflow-hidden cursor-pointer"
      >
        <div class="relative">
          <img
            src="https://placehold.co/200x300"
            alt="Demo Movie"
            class="w-full h-64 object-cover"
          />
          <div class="absolute top-2 right-2">
            <button
              class="favorite-btn bg-black/50 hover:bg-black/70 p-2 rounded-full"
            >
              🤍
            </button>
          </div>
          <div class="absolute bottom-2 left-2">
            <span class="bg-black/70 px-2 py-1 rounded text-xs">🇺🇸</span>
          </div>
        </div>
        <div class="p-4">
          <h4 class="font-semibold mb-2 truncate text-white">Demo Movie</h4>
          <div class="flex items-center justify-between text-sm text-gray-400">
            <span>2024</span>
            <div class="rating-stars">★★★★★</div>
          </div>
          <div class="mt-2">
            <span class="genre-tag px-2 py-1 rounded-full text-xs"
              >Hành động</span
            >
          </div>
        </div>
      </div>
      <!-- Lặp nhiều card tương tự để demo -->
    </div>
  </div>
</template>
