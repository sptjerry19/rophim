<template>
  <div class="border-b border-gray-700">
    <div class="flex space-x-8">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        @click="activeTab = tab.id"
        :class="[
          'py-4 px-2 border-b-2 font-medium transition-colors',
          activeTab === tab.id
            ? 'border-yellow-500 text-yellow-500'
            : 'border-transparent text-gray-400 hover:text-white',
        ]"
      >
        {{ tab.name }}
      </button>
    </div>
  </div>
</template>

<script setup>
const activeTab = ref("episodes");

const tabs = [
  { id: "episodes", name: "Tập phim" },
  { id: "gallery", name: "Gallery" },
  { id: "cast", name: "Diễn viên" },
  { id: "suggestions", name: "Đề xuất" },
];

defineEmits(["tab-change"]);
</script>
