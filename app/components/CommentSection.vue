<template>
  <div class="space-y-6">
    <!-- Comment Header -->
    <div class="flex items-center justify-between">
      <h3 class="text-xl font-bold text-white">
        Bình luận ({{ commentCount }})
      </h3>
      <div class="flex space-x-4">
        <button
          class="px-4 py-2 border-b-2 font-medium transition-colors"
          :class="
            activeTab === 'comments'
              ? 'border-yellow-500 text-yellow-500'
              : 'border-transparent text-gray-400'
          "
          @click="activeTab = 'comments'"
        >
          Bình luận
        </button>
        <button
          class="px-4 py-2 border-b-2 font-medium transition-colors"
          :class="
            activeTab === 'reviews'
              ? 'border-yellow-500 text-yellow-500'
              : 'border-transparent text-gray-400'
          "
          @click="activeTab = 'reviews'"
        >
          Đánh giá
        </button>
      </div>
    </div>

    <!-- Comment Input -->
    <div class="bg-gray-800 dark:bg-gray-700 rounded-lg p-4">
      <div class="flex space-x-3">
        <div class="w-10 h-10 bg-gray-600 rounded-full flex-shrink-0"></div>
        <div class="flex-1">
          <p class="text-gray-400 text-sm mb-2">
            Bình luận với tên {{ userName }}
          </p>
          <textarea
            v-model="newComment"
            placeholder="Viết bình luận..."
            class="w-full bg-gray-700 dark:bg-gray-600 text-white rounded-lg p-3 resize-none"
            rows="3"
            maxlength="1000"
          ></textarea>
          <div class="flex items-center justify-between mt-3">
            <div class="flex items-center space-x-4">
              <label class="flex items-center space-x-2 text-gray-400">
                <input type="checkbox" v-model="isSpoiler" class="rounded" />
                <span class="text-sm">Tiết lộ?</span>
              </label>
            </div>
            <div class="flex items-center space-x-3">
              <span class="text-gray-400 text-sm"
                >{{ newComment.length }}/1000</span
              >
              <button
                @click="submitComment"
                class="bg-yellow-500 hover:bg-yellow-600 text-black px-4 py-2 rounded-lg font-medium transition-colors"
              >
                Gửi
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Comments List -->
    <div class="space-y-4">
      <div
        v-for="comment in comments"
        :key="comment.id"
        class="bg-gray-800 dark:bg-gray-700 rounded-lg p-4"
      >
        <div class="flex space-x-3">
          <div class="w-10 h-10 bg-gray-600 rounded-full flex-shrink-0"></div>
          <div class="flex-1">
            <div class="flex items-center space-x-2 mb-2">
              <span class="text-white font-semibold">{{ comment.author }}</span>
              <span class="text-gray-400 text-sm">{{ comment.timeAgo }}</span>
            </div>
            <p class="text-gray-300 mb-3">{{ comment.content }}</p>
            <div class="flex space-x-4 text-sm">
              <button class="text-gray-400 hover:text-white">Trả lời</button>
              <button class="text-gray-400 hover:text-white">Thêm</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const activeTab = ref("comments");
const newComment = ref("");
const isSpoiler = ref(false);

const props = defineProps({
  commentCount: Number,
  userName: String,
  comments: Array,
});

const emit = defineEmits(["submit-comment"]);

const submitComment = () => {
  if (newComment.value.trim()) {
    emit("submit-comment", {
      content: newComment.value,
      isSpoiler: isSpoiler.value,
    });
    newComment.value = "";
    isSpoiler.value = false;
  }
};
</script>
