<template>
  <button
    @click="toggleDarkMode"
    class="p-2 rounded-full hover:bg-gray-700 transition-colors"
    :aria-label="isDark ? 'Chuyển sang light mode' : 'Chuyển sang dark mode'"
  >
    <i v-if="isDark" class="fas fa-sun text-yellow-400 text-lg"></i>
    <i v-else class="fas fa-moon text-gray-300 text-lg"></i>
  </button>
</template>

<script setup>
const isDark = ref(true);

const toggleDarkMode = () => {
  isDark.value = !isDark.value;
  if (isDark.value) {
    document.documentElement.classList.add("dark");
    localStorage.setItem("darkMode", "true");
  } else {
    document.documentElement.classList.remove("dark");
    localStorage.setItem("darkMode", "false");
  }
};

onMounted(() => {
  const savedMode = localStorage.getItem("darkMode");
  if (savedMode === "false") {
    isDark.value = false;
    document.documentElement.classList.remove("dark");
  } else {
    isDark.value = true;
    document.documentElement.classList.add("dark");
  }
});
</script>
