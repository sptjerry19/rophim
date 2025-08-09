<template>
  <div class="relative h-96 md:h-[500px] overflow-hidden">
    <!-- Background Image -->
    <div class="absolute inset-0">
      <img
        :src="backgroundImage"
        :alt="title"
        class="w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-black/60"></div>
    </div>

    <!-- Rating Box -->
    <div class="absolute top-4 right-4 bg-black/80 rounded-lg px-3 py-2">
      <div class="text-yellow-400 font-bold text-lg">{{ rating }}</div>
      <div class="text-white text-xs">Đánh giá</div>
    </div>

    <!-- Content Overlay -->
    <div class="relative z-10 h-full flex items-end">
      <div class="container mx-auto px-4 pb-8">
        <div class="grid md:grid-cols-3 gap-8">
          <!-- Poster and Info -->
          <div class="md:col-span-2">
            <div class="flex flex-col md:flex-row gap-6">
              <!-- Movie Poster -->
              <div class="flex-shrink-0">
                <img
                  :src="poster"
                  :alt="title"
                  class="w-48 h-72 object-cover rounded-lg shadow-lg"
                />
              </div>

              <!-- Movie Info -->
              <div class="flex-1 text-white">
                <h1 class="text-3xl md:text-4xl font-bold mb-2">{{ title }}</h1>
                <p class="text-gray-300 text-lg mb-4">{{ englishTitle }}</p>

                <!-- Metadata Tags -->
                <div class="flex flex-wrap gap-2 mb-4">
                  <span
                    class="bg-yellow-500 text-black px-2 py-1 rounded text-sm font-semibold"
                  >
                    IMDb {{ imdbRating }}
                  </span>
                  <span class="bg-gray-700 px-2 py-1 rounded text-sm">T13</span>
                  <span class="bg-gray-700 px-2 py-1 rounded text-sm">{{
                    year
                  }}</span>
                  <span class="bg-gray-700 px-2 py-1 rounded text-sm"
                    >Phần {{ part }}</span
                  >
                  <span class="bg-gray-700 px-2 py-1 rounded text-sm"
                    >Tập {{ currentEpisode }}</span
                  >
                </div>

                <!-- Genre Tags -->
                <div class="flex flex-wrap gap-2 mb-4">
                  <span
                    v-for="genre in genres"
                    :key="genre"
                    class="bg-gray-700 px-2 py-1 rounded text-sm"
                  >
                    {{ genre }}
                  </span>
                </div>

                <!-- Episode Progress -->
                <div class="text-gray-300 mb-4">
                  Đã chiếu: {{ currentEpisode }} / {{ totalEpisodes }} tập
                </div>

                <!-- Synopsis -->
                <div class="mb-4">
                  <h3 class="text-lg font-semibold mb-2">Giới thiệu</h3>
                  <p class="text-gray-300 leading-relaxed">{{ synopsis }}</p>
                </div>

                <!-- Additional Info -->
                <div class="grid grid-cols-2 md:grid-cols-3 gap-4 text-sm">
                  <div>
                    <span class="text-gray-400">Thời lượng:</span>
                    <span class="text-white ml-2">{{ runtime }}</span>
                  </div>
                  <div>
                    <span class="text-gray-400">Quốc gia:</span>
                    <span class="text-white ml-2">{{ country }}</span>
                  </div>
                  <div>
                    <span class="text-gray-400">Kênh:</span>
                    <span class="text-white ml-2">{{ network }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  englishTitle: String,
  poster: String,
  backgroundImage: String,
  rating: String,
  imdbRating: String,
  year: String,
  part: String,
  currentEpisode: Number,
  totalEpisodes: Number,
  genres: Array,
  synopsis: String,
  runtime: String,
  country: String,
  network: String,
});
</script>
