<template>
  <div class="space-y-4">
    <!-- Watch Now Button -->
    <button
      class="w-full bg-yellow-500 hover:bg-yellow-600 text-black font-bold py-4 px-6 rounded-lg flex items-center justify-center space-x-2 transition-colors"
    >
      <i class="fas fa-play text-xl"></i>
      <span class="text-lg">Xem Ngay</span>
    </button>

    <!-- Action Buttons Row -->
    <div class="flex space-x-2">
      <button
        class="flex-1 bg-gray-800 dark:bg-gray-700 hover:bg-gray-700 dark:hover:bg-gray-600 text-white py-3 px-4 rounded-lg flex items-center justify-center space-x-2 transition-colors"
      >
        <i class="fas fa-heart text-red-400"></i>
        <span>Yêu thích</span>
      </button>
      <button
        class="flex-1 bg-gray-800 dark:bg-gray-700 hover:bg-gray-700 dark:hover:bg-gray-600 text-white py-3 px-4 rounded-lg flex items-center justify-center space-x-2 transition-colors"
      >
        <i class="fas fa-plus text-blue-400"></i>
        <span>Thêm vào</span>
      </button>
      <button
        class="flex-1 bg-gray-800 dark:bg-gray-700 hover:bg-gray-700 dark:hover:bg-gray-600 text-white py-3 px-4 rounded-lg flex items-center justify-center space-x-2 transition-colors"
      >
        <i class="fas fa-paper-plane text-green-400"></i>
        <span>Chia sẻ</span>
      </button>
      <button
        class="flex-1 bg-gray-800 dark:bg-gray-700 hover:bg-gray-700 dark:hover:bg-gray-600 text-white py-3 px-4 rounded-lg flex items-center justify-center space-x-2 transition-colors"
      >
        <i class="fas fa-comment text-purple-400"></i>
        <span>Bình luận</span>
      </button>
    </div>

    <!-- Advertisement Banner -->
    <div
      class="bg-gray-800 dark:bg-gray-700 rounded-lg p-4 flex items-center justify-between"
    >
      <div class="flex-1">
        <p class="text-white font-semibold">2 HẾT TIỀN RỒI !!!</p>
        <p class="text-white font-semibold">BỚI GIÚP 2 CHÉN NÀY...</p>
      </div>
      <div class="flex items-center space-x-2">
        <div
          class="w-8 h-8 bg-gray-600 rounded-full flex items-center justify-center"
        >
          <i class="fas fa-play text-white text-xs"></i>
        </div>
        <span class="text-gray-400 text-sm">Chưa biết quảng cáo cái gì ??</span>
      </div>
    </div>
  </div>
</template>
