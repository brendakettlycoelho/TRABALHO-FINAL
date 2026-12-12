<script setup>
import MusicCard from './MusicCard.vue'

defineProps({
  songs: {
    type: Array,
    required: true,
  },
  favoriteIds: {
    type: Array,
    default: () => [],
  },
  emptyTitle: {
    type: String,
    default: 'Nenhuma música encontrada',
  },
  emptyMessage: {
    type: String,
    default: 'Tente outra busca ou escolha um gênero diferente.',
  },
})

defineEmits(['toggle-favorite'])
</script>

<template>
  <div v-if="songs.length" class="music-grid">
    <MusicCard
      v-for="song in songs"
      :key="song.id"
      :song="song"
      :is-favorite="favoriteIds.includes(song.id)"
      @toggle-favorite="$emit('toggle-favorite', $event)"
    />
  </div>
  <div v-else class="empty-state">
    <span class="empty-icon" aria-hidden="true">♫</span>
    <h3>{{ emptyTitle }}</h3>
    <p>{{ emptyMessage }}</p>
  </div>
</template>
