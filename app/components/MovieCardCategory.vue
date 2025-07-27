<template>
  <div class="flex flex-col md:flex-row md:items-start md:space-x-4">
    <div class="flex flex-col flex-shrink-0 w-36 md:w-44 text-left space-y-2">
      <h3 class="font-semibold text-white text-lg leading-tight">
        <span :class="colorClass">{{ titleHighlight }}</span>
        <br />
        <span class="text-white">{{ titleRest }}</span>
      </h3>
      <button
        aria-label="Xem toàn bộ"
        class="text-xs text-gray-400 hover:text-white flex items-center space-x-1"
      >
        <span>Xem toàn bộ</span>
        <i class="fas fa-chevron-right text-[10px]"></i>
      </button>
    </div>
    <div
      class="flex overflow-x-auto scrollbar-hide space-x-3 py-1 md:flex-wrap md:overflow-visible md:space-x-4 md:space-y-4 md:grid md:grid-cols-5 md:auto-rows-min"
      tabindex="0"
    >
      <article
        v-for="(movie, idx) in movies"
        :key="idx"
        class="relative w-[140px] md:w-auto md:max-w-[180px] rounded-md overflow-hidden"
      >
        <div
          v-if="movie.badge1"
          class="absolute top-1 left-1 bg-[#3B3B3B] text-[9px] text-white px-1 rounded-sm font-semibold select-none"
        >
          {{ movie.badge1 }}
        </div>
        <div
          v-if="movie.badge2"
          class="absolute top-1 left-[3.5rem] bg-[#2E7D32] text-[9px] text-white px-1 rounded-sm font-semibold select-none"
        >
          {{ movie.badge2 }}
        </div>
        <img
          :alt="movie.alt"
          :src="movie.img"
          class="rounded-md w-full h-auto object-cover"
          height="100"
          width="180"
          loading="lazy"
        />
        <div
          class="mt-1 text-[10px] font-semibold text-white leading-tight truncate"
        >
          {{ movie.title }}
        </div>
        <div class="text-[8px] text-gray-400 leading-tight">
          {{ movie.subtitle }}
        </div>
      </article>
    </div>
  </div>
</template>
<script setup>
const props = defineProps({
  titleHighlight: String,
  titleRest: String,
  colorClass: String,
  movies: Array,
});
</script>
