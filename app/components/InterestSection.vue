<!-- app/components/InterestSection.vue -->
<template>
  <!-- Copy phần "Bạn đang quan tâm gì?" từ index.vue vào đây -->
  <section
    class="w-full pt-20 pb-20 px-10 sm:px-6 md:px-48 mb-20 bg-gradient-to-tr from-[#616161] to-[#272727] fade-mask"
  >
    <h3 class="text-white font-semibold text-lg mb-6">Bạn đang quan tâm gì?</h3>
    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-7 gap-4">
      <a
        class="bg-gradient-to-tr from-[#4f6ef7] to-[#2a4bdb] rounded-lg p-5 flex flex-col justify-between"
        href="#"
      >
        <h4 class="text-white font-bold text-xl mb-2">Marvel</h4>
        <p class="text-white text-xs opacity-70 flex items-center">
          Xem chủ đề
          <i class="fas fa-chevron-right ml-1 text-[10px]"> </i>
        </p>
      </a>
      <a
        class="bg-gradient-to-tr from-[#9a9ec3] to-[#7a7ea3] rounded-lg p-5 flex flex-col justify-between"
        href="#"
      >
        <h4 class="text-white font-bold text-xl mb-2">4K</h4>
        <p class="text-white text-xs opacity-70 flex items-center">
          Xem chủ đề
          <i class="fas fa-chevron-right ml-1 text-[10px]"> </i>
        </p>
      </a>
      <a
        class="bg-gradient-to-tr from-[#4aa68a] to-[#2a7a6a] rounded-lg p-5 flex flex-col justify-between"
        href="#"
      >
        <h4 class="text-white font-bold text-xl mb-2">Sitcom</h4>
        <p class="text-white text-xs opacity-70 flex items-center">
          Xem chủ đề
          <i class="fas fa-chevron-right ml-1 text-[10px]"> </i>
        </p>
      </a>
      <a
        class="bg-gradient-to-tr from-[#9a8ac3] to-[#7a6aa3] rounded-lg p-5 flex flex-col justify-between"
        href="#"
      >
        <h4 class="text-white font-bold text-xl mb-2">Lồng Tiếng Cực Mạnh</h4>
        <p class="text-white text-xs opacity-70 flex items-center">
          Xem chủ đề
          <i class="fas fa-chevron-right ml-1 text-[10px]"> </i>
        </p>
      </a>
      <a
        class="bg-gradient-to-tr from-[#db8a7a] to-[#ba6a5a] rounded-lg p-5 flex flex-col justify-between"
        href="#"
      >
        <h4 class="text-white font-bold text-xl mb-2">Xuyên Không</h4>
        <p class="text-white text-xs opacity-70 flex items-center">
          Xem chủ đề
          <i class="fas fa-chevron-right ml-1 text-[10px]"> </i>
        </p>
      </a>
      <a
        class="bg-gradient-to-tr from-[#c35a5a] to-[#a33a3a] rounded-lg p-5 flex flex-col justify-between"
        href="#"
      >
        <h4 class="text-white font-bold text-xl mb-2">Cổ Trang</h4>
        <p class="text-white text-xs opacity-70 flex items-center">
          Xem chủ đề
          <i class="fas fa-chevron-right ml-1 text-[10px]"> </i>
        </p>
      </a>
      <a
        class="bg-gradient-to-tr from-[#6a6e8a] to-[#4a4e6a] rounded-lg p-5 flex flex-col justify-center items-center text-white font-bold text-xl"
        href="#"
      >
        +4 chủ đề
      </a>
    </div>
  </section>
</template>

<style>
.fade-mask {
  -webkit-mask-image: linear-gradient(
    to bottom,
    rgba(0, 0, 0, 0.5),
    rgba(0, 0, 0, 1)
  );
  mask-image: linear-gradient(to bottom, rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 1));
}
</style>

<script setup>
// Nếu có props hoặc logic, thêm ở đây
</script>
