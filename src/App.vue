<script setup>
import { computed, ref } from 'vue'
import Header from './components/Header.vue'
import GenreFilter from './components/GenreFilter.vue'
import MusicList from './components/MusicList.vue'
import SearchBar from './components/SearchBar.vue'
import Sidebar from './components/Sidebar.vue'
import { songs } from './data/songs'

const activePage = ref('home')
const searchTerm = ref('')
const selectedGenre = ref('Todos')
const favoriteIds = ref([])
const genres = ['Todos', 'Pop', 'Rock', 'Rap', 'Eletrônica', 'Sertanejo', 'MPB']

const filteredSongs = computed(() => {
  const query = searchTerm.value.trim().toLocaleLowerCase('pt-BR')

  return songs.filter((song) => {
    const matchesGenre = selectedGenre.value === 'Todos' || song.genre === selectedGenre.value
    const matchesQuery =
      !query ||
      song.title.toLocaleLowerCase('pt-BR').includes(query) ||
      song.artist.toLocaleLowerCase('pt-BR').includes(query)

    return matchesGenre && matchesQuery
  })
})

const favoriteSongs = computed(() =>
  filteredSongs.value.filter((song) => favoriteIds.value.includes(song.id)),
)

const visibleSongs = computed(() =>
  activePage.value === 'favorites' ? favoriteSongs.value : filteredSongs.value,
)

const popularSongs = computed(() => songs.filter((song) => song.popular).slice(0, 4))
const recentSongs = computed(() =>
  [...songs].sort((first, second) => second.added - first.added).slice(0, 4),
)

function toggleFavorite(songId) {
  favoriteIds.value = favoriteIds.value.includes(songId)
    ? favoriteIds.value.filter((id) => id !== songId)
    : [...favoriteIds.value, songId]
}

function navigate(page) {
  activePage.value = page
  searchTerm.value = ''
  selectedGenre.value = 'Todos'
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <div class="app-shell">
    <Sidebar :active-page="activePage" @navigate="navigate" />

    <main class="main-content">
      <Header :active-page="activePage" @navigate="navigate" />

      <div class="page-content">
        <template v-if="activePage === 'home'">
          <section class="welcome-hero">
            <p class="eyebrow">Bem-vindo ao MusicBox</p>
            <h1>Descubra músicas para todos os momentos.</h1>
            <p class="hero-description">
              Explore artistas, encontre novos sons e salve suas músicas favoritas.
            </p>
            <button class="primary-button" @click="navigate('catalog')">Explorar catálogo</button>
          </section>

          <section class="content-section">
            <div class="section-heading">
              <h2>Músicas populares</h2>
              <button class="text-link" @click="navigate('catalog')">Ver catálogo</button>
            </div>
            <MusicList
              :songs="popularSongs"
              :favorite-ids="favoriteIds"
              @toggle-favorite="toggleFavorite"
            />
          </section>

          <section class="content-section">
            <div class="section-heading">
              <h2>Adicionadas recentemente</h2>
              <button class="text-link" @click="navigate('catalog')">Ver catálogo</button>
            </div>
            <MusicList
              :songs="recentSongs"
              :favorite-ids="favoriteIds"
              @toggle-favorite="toggleFavorite"
            />
          </section>
        </template>

        <template v-else>
          <section class="catalog-heading">
            <h1>{{ activePage === 'favorites' ? 'Suas músicas favoritas' : 'Catálogo musical' }}</h1>
            <p>
              {{ activePage === 'favorites'
                ? 'Músicas que você escolheu guardar.'
                : 'Pesquise por música ou artista, ou filtre por gênero.' }}
            </p>
          </section>

          <SearchBar v-model="searchTerm" />

          <div class="catalog-toolbar">
            <h2>{{ activePage === 'favorites' ? 'Favoritos' : 'Todas as músicas' }}</h2>
            <span class="results-count">
              {{ visibleSongs.length }} {{ visibleSongs.length === 1 ? 'música' : 'músicas' }}
            </span>
          </div>

          <GenreFilter v-model="selectedGenre" :genres="genres" />
          <MusicList
            :songs="visibleSongs"
            :favorite-ids="favoriteIds"
            :empty-title="activePage === 'favorites' && favoriteIds.length === 0 ? 'Nenhum favorito ainda' : undefined"
            :empty-message="activePage === 'favorites' && favoriteIds.length === 0
              ? 'Use o coração em uma música para adicioná-la aos favoritos.'
              : 'Tente outra busca ou selecione um gênero diferente.'"
            @toggle-favorite="toggleFavorite"
          />
        </template>

        <footer class="page-footer">MusicBox · Descubra seu próximo som favorito.</footer>
      </div>
    </main>
  </div>
</template>
