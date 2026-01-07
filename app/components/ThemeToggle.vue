<script setup lang="ts">
import { ref, onMounted } from 'vue'

const isDark = ref(true)

const toggleTheme = () => {
  isDark.value = !isDark.value
  const theme = isDark.value ? 'dark' : 'light'
  document.documentElement.setAttribute('data-theme', theme)
  localStorage.setItem('theme', theme)
}

onMounted(() => {
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme) {
    isDark.value = savedTheme === 'dark'
    document.documentElement.setAttribute('data-theme', savedTheme)
  } else {
    // Default to dark
    document.documentElement.setAttribute('data-theme', 'dark')
  }
})
</script>

<template>
  <button @click="toggleTheme" class="theme-toggle" :aria-label="isDark ? 'Switch to Light Mode' : 'Switch to Dark Mode'">
    <span v-if="isDark" class="icon sun">☀</span>
    <span v-else class="icon moon">☾</span>
  </button>
</template>

<style scoped>
.theme-toggle {
  background: transparent;
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-left: 16px;
}

.theme-toggle:hover {
  background-color: var(--bg-tertiary);
  border-color: var(--text-primary);
}

.icon {
  font-size: 1.2rem;
  line-height: 1;
}

.sun {
  color: var(--text-primary);
}

.moon {
  color: var(--text-primary);
}
</style>
