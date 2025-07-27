<template>
  <!-- Top horizontal scroll section -->
  <section>
    <div class="flex items-center justify-between mb-4">
      <h2 class="font-semibold text-white text-base md:text-lg">
        Xem tiếp của bạn
      </h2>
      <button
        aria-label="Next"
        class="text-gray-400 hover:text-white transition"
      >
        <i class="fas fa-chevron-right text-lg"> </i>
      </button>
    </div>
    <div
      aria-label="Continue watching movies"
      class="flex space-x-4 overflow-x-auto scrollbar-hide pb-2"
      tabindex="0"
    >
      <!-- Each movie card -->
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Ngưu Lang Chức Nữ"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Ngưu Lang Chức Nữ showing two young people smiling, a girl and a boy in school uniforms"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/b1e6ad75-fd3d-4367-1e66-44a3ebc17787.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>Tập 1 • 11m / 1h 01m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Ngưu Lang Chức Nữ
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">Head Over Heels</div>
        </div>
      </article>
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Bí Kíp Luyện Rồng"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Bí Kíp Luyện Rồng showing a dragon and a person on a cliff at sunset"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/3be7967d-57df-46a7-d20e-d122193ac41a.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>09m / 2h 07m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Bí Kíp Luyện Rồng
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">
            How to Train Your Dragon
          </div>
        </div>
      </article>
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Trò Chơi Con Mực"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Trò Chơi Con Mực showing a group of people in green tracksuits in front of a large tree with a doll"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/3c794ac1-d757-4662-1519-98a40701a525.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>P.3 • Tập 6 • 47m / 5m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Trò Chơi Con Mực
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">Squid Game</div>
        </div>
      </article>
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Kiện Tướng"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Kiện Tướng showing a group of people in basketball uniforms on a bright yellow and blue background"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/3f810232-af37-44ad-0d54-966d040aac31.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>Tập 1 • 02m / 1h 31m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Kiện Tướng
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">Good Boy</div>
        </div>
      </article>
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Chiếc Bật Lửa Và Vây Công Chúa"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Chiếc Bật Lửa Và Vây Công Chúa showing a young man and woman looking at each other in a snowy background"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/55726acc-b564-48ce-bf95-d1c70bd3b1b4.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>Tập 36 • 47m / 50m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Chiếc Bật Lửa Và Vây Công Chúa
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">
            Lighter and Princess
          </div>
        </div>
      </article>
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Bí Kíp Luyện Rồng"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Bí Kíp Luyện Rồng showing a man riding a black dragon with other dragons flying in the background"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/7c615cf2-2705-4ea4-bbe6-a34ea2e2f42c.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>Tập 20 • 21m / 23m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Bí Kíp Luyện Rồng
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">
            Dragons: Rider of Berk
          </div>
        </div>
      </article>
      <article
        class="relative flex-shrink-0 w-[120px] sm:w-[140px] md:w-[160px] lg:w-[180px]"
      >
        <button
          aria-label="Remove Bí Kíp Luyện Rồng: Vùng Đất Bí Ẩn"
          class="absolute top-1 right-1 z-10 bg-[#1B1E28] rounded-full w-5 h-5 flex items-center justify-center text-gray-400 hover:text-white"
        >
          <i class="fas fa-times text-xs"> </i>
        </button>
        <img
          alt="Poster of Bí Kíp Luyện Rồng: Vùng Đất Bí Ẩn showing two men and two dragons in a fantasy world"
          class="rounded-md w-full h-auto object-cover"
          height="240"
          loading="lazy"
          src="https://storage.googleapis.com/a1aa/image/37c6956a-4e94-47e3-e6af-f897f7b56364.jpg"
          width="160"
        />
        <div class="mt-2 text-[9px] text-gray-400 text-center leading-tight">
          <div>1h 38m / 1h 45m</div>
          <div class="font-semibold text-[10px] text-white mt-0.5">
            Bí Kíp Luyện Rồng: Vùng Đất Bí Ẩn
          </div>
          <div class="text-[8px] text-gray-400 mt-0.5">
            How to Train Your Dragon: The Hidden World
          </div>
        </div>
      </article>
    </div>
  </section>
</template>
