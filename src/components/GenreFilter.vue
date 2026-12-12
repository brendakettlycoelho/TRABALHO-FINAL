<script setup>
defineProps({
  modelValue: {
    type: String,
    default: 'Todos',
  },
  genres: {
    type: Array,
    required: true,
  },
})

defineEmits(['update:modelValue'])
</script>

<template>
  <div class="genre-filter" aria-label="Filtrar por gênero musical">
    <button
      v-for="genre in genres"
      :key="genre"
      class="genre-chip"
      :class="{ 'is-selected': modelValue === genre }"
      :aria-pressed="modelValue === genre"
      @click="$emit('update:modelValue', genre)"
    >
      {{ genre }}
    </button>
  </div>
</template>
