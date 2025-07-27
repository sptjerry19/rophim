<template>
  <div>
    <HeroSection />
    <InterestSection />
    <div class="max-w-[1280px] mx-auto px-4 py-8 space-y-12 font-sans">
      <Seemore />
      <MovieCategory />
    </div>
    <HeroBanner />
    <GenreCategories />
    <FeaturedMovies />
  </div>
</template>
<script setup>
import Seemore from "~/components/Seemore.vue";
import HeroSection from "../components/HeroSection.vue";
import InterestSection from "../components/InterestSection.vue";
import MovieCategory from "../components/MovieCategory.vue";
import HeroBanner from "../components/HeroBanner.vue";
import GenreCategories from "../components/GenreCategories.vue";
import FeaturedMovies from "../components/FeaturedMovies.vue";
</script>

<style>
/* Custom font for the main title */
.font-medieval {
  font-family: "MedievalSharp", cursive;
  text-shadow: 0 0 5px #bfbfbf, 0 0 10px #bfbfbf, 0 0 15px #bfbfbf;
}
/* subtle grid overlay on background image */
.bg-grid {
  background-image: linear-gradient(
      rgba(255 255 255 / 0.1) 1px,
      transparent 1px
    ),
    linear-gradient(90deg, rgba(255 255 255 / 0.1) 1px, transparent 1px);
  background-size: 20px 20px;
}
</style>
