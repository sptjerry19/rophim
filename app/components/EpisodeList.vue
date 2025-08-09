<template>
  <div class="space-y-4">
    <!-- Episode Section Header -->
    <div class="flex items-center justify-between">
      <div class="flex items-center space-x-4">
        <h3 class="text-xl font-bold text-white">Phần {{ part }}</h3>
        <i class="fas fa-chevron-down text-gray-400"></i>
      </div>
      <div class="flex items-center space-x-4">
        <div class="flex space-x-2">
          <button
            class="bg-gray-700 hover:bg-gray-600 text-white px-3 py-1 rounded text-sm transition-colors"
          >
            Phụ đề
          </button>
          <button
            class="bg-gray-700 hover:bg-gray-600 text-white px-3 py-1 rounded text-sm transition-colors"
          >
            Thuyết minh giọng Nam
          </button>
        </div>
        <button class="text-gray-400 hover:text-white text-sm">Rút gọn</button>
      </div>
    </div>

    <!-- Episode Grid -->
    <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-5 gap-3">
      <button
        v-for="episode in episodes"
        :key="episode.number"
        class="bg-gray-800 dark:bg-gray-700 hover:bg-gray-700 dark:hover:bg-gray-600 rounded-lg p-3 text-center transition-colors"
        :class="{ 'ring-2 ring-yellow-500': episode.isWatched }"
      >
        <div class="flex items-center justify-center space-x-2">
          <i class="fas fa-play text-yellow-500"></i>
          <span class="text-white font-semibold">Tập {{ episode.number }}</span>
        </div>
        <div v-if="episode.duration" class="text-gray-400 text-xs mt-1">
          {{ episode.duration }}
        </div>
      </button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  part: Number,
  episodes: Array,
});
</script>
