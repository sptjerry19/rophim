<template>
  <div>
    <!-- Hero Section -->
    <MovieDetailHero
      :title="movieData.title"
      :english-title="movieData.englishTitle"
      :poster="movieData.poster"
      :background-image="movieData.backgroundImage"
      :rating="movieData.rating"
      :imdb-rating="movieData.imdbRating"
      :year="movieData.year"
      :part="movieData.part"
      :current-episode="movieData.currentEpisode"
      :total-episodes="movieData.totalEpisodes"
      :genres="movieData.genres"
      :synopsis="movieData.synopsis"
      :runtime="movieData.runtime"
      :country="movieData.country"
      :network="movieData.network"
    />

    <!-- Main Content -->
    <div class="container mx-auto px-4 py-8">
      <div class="grid md:grid-cols-3 gap-8">
        <!-- Left Column - Action Buttons -->
        <div class="md:col-span-1">
          <MovieActionButtons />
        </div>

        <!-- Right Column - Content -->
        <div class="md:col-span-2">
          <!-- Episode Notification -->
          <EpisodeNotification
            :next-episode="11"
            air-time="08:30"
            air-date="29-07-2025"
          />

          <!-- Tabs -->
          <MovieTabs @tab-change="handleTabChange" />

          <!-- Tab Content -->
          <div class="mt-6">
            <!-- Episodes Tab -->
            <div v-if="activeTab === 'episodes'">
              <EpisodeList :part="1" :episodes="episodes" />
            </div>

            <!-- Comments Tab -->
            <div v-if="activeTab === 'comments'">
              <CommentSection
                :comment-count="3086"
                :user-name="'Phạm Duy Linh'"
                :comments="comments"
                @submit-comment="handleSubmitComment"
              />
            </div>

            <!-- Other tabs can be added here -->
            <div v-if="activeTab === 'gallery'" class="text-white">
              <h3 class="text-xl font-bold mb-4">Gallery</h3>
              <p class="text-gray-400">Gallery content coming soon...</p>
            </div>

            <div v-if="activeTab === 'cast'" class="text-white">
              <h3 class="text-xl font-bold mb-4">Diễn viên</h3>
              <p class="text-gray-400">Cast information coming soon...</p>
            </div>

            <div v-if="activeTab === 'suggestions'" class="text-white">
              <h3 class="text-xl font-bold mb-4">Đề xuất</h3>
              <p class="text-gray-400">Similar movies coming soon...</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import MovieDetailHero from "../../components/MovieDetailHero.vue";
import MovieActionButtons from "../../components/MovieActionButtons.vue";
import MovieTabs from "../../components/MovieTabs.vue";
import EpisodeNotification from "../../components/EpisodeNotification.vue";
import EpisodeList from "../../components/EpisodeList.vue";
import CommentSection from "../../components/CommentSection.vue";

const route = useRoute();
const activeTab = ref("episodes");

// Mock data - in real app, this would come from API
const movieData = {
  title: "Ngưu Lang Chức Nữ",
  englishTitle: "Head Over Heels",
  poster:
    "https://storage.googleapis.com/a1aa/image/b1e6ad75-fd3d-4367-1e66-44a3ebc17787.jpg",
  backgroundImage:
    "https://storage.googleapis.com/a1aa/image/b1e6ad75-fd3d-4367-1e66-44a3ebc17787.jpg",
  rating: "9.0",
  imdbRating: "8.5",
  year: "2025",
  part: "1",
  currentEpisode: 10,
  totalEpisodes: 12,
  genres: ["Tình Cảm", "Hài", "Kỳ Ảo", "Tuổi Trẻ", "Lãng Mạn", "Chuyển Thể"],
  synopsis:
    "Câu chuyện về Seong Ah, một cô gái trẻ gặp gỡ Gyeon Woo trong hoàn cảnh đặc biệt. Từ đó mở ra một câu chuyện tình yêu đầy thú vị và hài hước.",
  runtime: "1h 00m",
  country: "Hàn Quốc",
  network: "tvN",
};

const episodes = Array.from({ length: 10 }, (_, i) => ({
  number: i + 1,
  duration: "1h 00m",
  isWatched: i < 9, // First 9 episodes are watched
}));

const comments = [
  {
    id: 1,
    author: "dee 00",
    timeAgo: "8 phút trước",
    content: "n9 nu9 của t đủ khổ r 💔",
  },
];

const handleTabChange = (tabId) => {
  activeTab.value = tabId;
};

const handleSubmitComment = (commentData) => {
  console.log("New comment:", commentData);
  // In real app, this would send to API
};
</script>
