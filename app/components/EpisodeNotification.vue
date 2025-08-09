<template>
  <div class="bg-gradient-to-r from-purple-600 to-pink-600 rounded-lg p-4 mb-6">
    <div class="flex items-center space-x-3">
      <div
        class="w-10 h-10 bg-white/20 rounded-full flex items-center justify-center"
      >
        <i class="fas fa-bell text-white"></i>
      </div>
      <div class="flex-1">
        <p class="text-white font-semibold">
          Tập {{ nextEpisode }} sẽ phát sóng {{ airTime }} ngày {{ airDate }}.
        </p>
        <p class="text-white/90 text-sm">Các bạn nhớ đón xem nhé 😉</p>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  nextEpisode: Number,
  airTime: String,
  airDate: String,
});
</script>
