<script setup>
defineProps({
  activePage: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(['navigate'])

const pageTitles = {
  home: 'Início',
  catalog: 'Catálogo musical',
  favorites: 'Favoritos',
}
</script>

<template>
  <header class="topbar">
    <button class="mobile-brand" @click="emit('navigate', 'home')">
      <span class="brand-mark" aria-hidden="true">♫</span>
      MusicBox
    </button>
    <span class="page-title">{{ pageTitles[activePage] }}</span>
  </header>
</template>
