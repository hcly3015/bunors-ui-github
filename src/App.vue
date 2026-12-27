<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import IndexPage from '@/views/index.vue'
import GameHub, { type GameTab } from '@/views/games/GameHub.vue'

const currentHash = ref(window.location.hash)

const syncHash = () => {
  currentHash.value = window.location.hash
}

onMounted(() => {
  window.addEventListener('hashchange', syncHash)
})

onUnmounted(() => {
  window.removeEventListener('hashchange', syncHash)
})

const isGamesView = computed(() => currentHash.value.startsWith('#games'))

const activeGameTab = computed<GameTab>(() => {
  const hash = currentHash.value
  if (hash === '#games/christmas-tree') return 'christmas-tree'
  if (hash === '#games/2048') return '2048'
  if (hash === '#games/memory-match') return 'memory-match'
  return 'lobby'
})

const openGames = (tab?: GameTab) => {
  window.location.hash = tab && tab !== 'lobby' ? `#games/${tab}` : '#games'
}

const backToPortal = () => {
  window.location.hash = ''
}
</script>

<template>
  <GameHub
    v-if="isGamesView"
    :active-tab="activeGameTab"
    @select-tab="openGames"
    @back="backToPortal"
  />
  <IndexPage v-else @open-games="openGames()" />
</template>
