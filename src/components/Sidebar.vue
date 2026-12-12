<script setup>
defineProps({
  activePage: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(['navigate'])

const links = [
  { id: 'home', label: 'Início', icon: '⌂' },
  { id: 'catalog', label: 'Explorar', icon: '⌕' },
  { id: 'favorites', label: 'Favoritos', icon: '♡' },
]
</script>

<template>
  <aside class="sidebar">
    <a class="brand" href="#" @click.prevent="emit('navigate', 'home')">
      <span class="brand-mark" aria-hidden="true">♫</span>
      <span>MusicBox</span>
    </a>

    <nav class="side-nav" aria-label="Navegação principal">
      <button
        v-for="link in links"
        :key="link.id"
        class="nav-link"
        :class="{ 'is-active': activePage === link.id }"
        :aria-current="activePage === link.id ? 'page' : undefined"
        @click="emit('navigate', link.id)"
      >
        <span class="nav-icon" aria-hidden="true">{{ link.icon }}</span>
        <span>{{ link.label }}</span>
      </button>
    </nav>
  </aside>
</template>
