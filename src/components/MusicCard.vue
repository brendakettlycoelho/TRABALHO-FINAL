<script setup>
defineProps({
  song: {
    type: Object,
    required: true,
  },
  isFavorite: {
    type: Boolean,
    default: false,
  },
})

defineEmits(['toggle-favorite'])
</script>

<template>
  <article class="music-card">
    <div class="card-artwork">
      <img :src="song.cover" :alt="`Capa do álbum ${song.album}`" loading="lazy" />
      <button
        class="favorite-button"
        :class="{ 'is-favorite': isFavorite }"
        :aria-label="isFavorite ? `Remover ${song.title} dos favoritos` : `Adicionar ${song.title} aos favoritos`"
        :aria-pressed="isFavorite"
        @click="$emit('toggle-favorite', song.id)"
      >
        {{ isFavorite ? '♥' : '♡' }}
      </button>
    </div>
    <div class="card-details">
      <h3 :title="song.title">{{ song.title }}</h3>
      <p>{{ song.artist }}</p>
      <span class="genre-tag">{{ song.genre }}</span>
    </div>
  </article>
</template>
