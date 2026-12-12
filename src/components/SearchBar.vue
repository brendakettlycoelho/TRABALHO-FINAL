<script setup>
defineProps({
  modelValue: {
    type: String,
    default: '',
  },
})

defineEmits(['update:modelValue'])
</script>

<template>
  <label class="search-field">
    <span class="search-icon" aria-hidden="true"></span>
    <input
      :value="modelValue"
      type="search"
      placeholder="Busque por música ou artista..."
      aria-label="Buscar por música ou artista"
      @input="$emit('update:modelValue', $event.target.value)"
    />
    <kbd>⌘ K</kbd>
  </label>
</template>
