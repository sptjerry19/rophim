<!-- app/components/HeroSection.vue -->
<template>
  <!-- Copy phần hero/banner từ index.vue vào đây -->
  <section
    class="relative bg-cover bg-center bg-no-repeat drop-shadow-indigo-500"
    style="
      background-image: url('https://static.nutscdn.com/vimg/1920-0/4954888b2af61ce4ea2353c8428a7152.jpg');
    "
  >
    <div
      class="max-w-full w-4/5 max-h-screen mx-auto px-4 sm:px-6 md:px-10 py-60 flex flex-col md:flex-row md:items-center md:justify-between"
    >
      <div class="max-w-xl text-left text-[#d6caa6]">
        <h2
          class="font-medieval text-3xl sm:text-4xl md:text-5xl leading-tight mb-1 select-none"
        >
          Bí Kíp Luyện Rồng
        </h2>
        <p class="text-xs text-yellow-300 font-light mb-2">
          How to Train Your Dragon
        </p>
        <div class="flex flex-wrap gap-1 mb-3 text-[10px] font-semibold">
          <span class="bg-[#3a2a0a] rounded px-1.5 py-[2px]">
            IMDb
            <span class="font-bold"> 8.0 </span>
          </span>
          <span
            class="bg-yellow-300 text-black rounded px-1.5 py-[2px] font-bold"
          >
            4K
          </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> T13 </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> 2025 </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> 1h 50m </span>
        </div>
        <div
          class="flex flex-wrap gap-1 mb-3 text-[10px] font-semibold text-gray-300"
        >
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> Hành Động </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> Chiếu Rạp </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> Gia Đình </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> Kỳ Ảo </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> Viễn Tưởng </span>
          <span class="bg-gray-700 rounded px-1.5 py-[2px]"> Phiêu Lưu </span>
        </div>
        <p class="text-[11px] max-w-md mb-6 leading-tight text-white/90">
          Câu chuyện về một chàng trai trẻ với ước mơ trở thành thợ săn rồng,
          nhưng định mệnh lại đưa đẩy anh đến tình bạn bất ngờ với một chú rồng.
          Giống như bộ phim hay gốc từ năm 2010, Bí Kíp Luyện Rồng phiên bản
          live-action lần này diễn ra trên Đảo Berk, nơi người Viking và rồng đã
          là...
        </p>
        <div class="flex items-center space-x-4">
          <button
            aria-label="Play movie"
            class="bg-yellow-300 text-black w-14 h-14 rounded-full flex items-center justify-center hover:brightness-110 transition"
          >
            <i class="fas fa-play text-2xl ml-[2px]"> </i>
          </button>
          <button
            aria-label="Add to favorites"
            class="border border-yellow-300 rounded-full w-10 h-10 flex items-center justify-center hover:bg-yellow-300 hover:text-black transition"
          >
            <i class="fas fa-heart"> </i>
          </button>
          <button
            aria-label="More info"
            class="border border-yellow-300 rounded-full w-10 h-10 flex items-center justify-center hover:bg-yellow-300 hover:text-black transition"
          >
            <i class="fas fa-info"> </i>
          </button>
        </div>
      </div>
      <div class="hidden md:flex items-center space-x-2">
        <img
          alt="User avatar 1, two people smiling"
          class="rounded border border-white"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/7969b4dc-00b8-4f3b-a239-1b1b6c2ef863.jpg"
          width="40"
        />
        <img
          alt="Dragon silhouette on sunset background"
          class="rounded border border-white"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/351a7228-df47-4744-84df-928b86969e5a.jpg"
          width="40"
        />
        <img
          alt="Purple abstract background"
          class="rounded border border-white"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/751f6f50-364f-4900-0ec2-91e3af423307.jpg"
          width="40"
        />
        <img
          alt="Red movie scene with people"
          class="rounded border border-white"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/4377cc9e-0c89-4cc8-cb8b-0e5c046c72e8.jpg"
          width="40"
        />
        <img
          alt="Cityscape with tall buildings"
          class="rounded border border-white"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/647e2ed6-c818-4b0c-ef4e-a82d19cbabde.jpg"
          width="40"
        />
        <img
          alt="Group of people in a movie scene"
          class="rounded border border-white"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/3ca92b11-f574-4eb6-7e58-51578593df1e.jpg"
          width="40"
        />
      </div>
    </div>
    <!-- <div
      class="max-w-4xl mx-auto border border-white/50 rounded mt-10 mb-20 flex items-center justify-between px-4 py-3 bg-[#121826]"
    >
      <div class="flex items-center space-x-3">
        <img
          alt="Illustration of a man holding a large credit card"
          class="w-20 h-auto"
          height="50"
          src="https://storage.googleapis.com/a1aa/image/36b991f5-9e97-4571-13fa-4f6037c8ba75.jpg"
          width="80"
        />
        <p class="text-white font-extrabold text-lg leading-tight max-w-xs">
          2 HẾT TIỀN RỒI !!!
          <br />
          BÓI GIÚP 2 CHÉN NÀY...
        </p>
      </div>
      <div class="flex flex-col items-center space-y-1 text-xs text-white/80">
        <p class="italic rotate-12 select-none">
          Chưa biết quảng cáo cái gì ??
        </p>
        <img
          alt="RoPhim logo with circular shape and yellow and white colors"
          class="w-10 h-10"
          height="40"
          src="https://storage.googleapis.com/a1aa/image/c2e0671a-c077-4c4e-dbed-fba3228d323e.jpg"
          width="40"
        />
      </div>
    </div> -->
  </section>
</template>
<script setup>
// Nếu có props hoặc logic, thêm ở đây
</script>
