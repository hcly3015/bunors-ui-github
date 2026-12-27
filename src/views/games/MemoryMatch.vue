<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

type DifficultyKey = 'easy' | 'classic' | 'challenge'

interface DifficultyConfig {
  key: DifficultyKey
  label: string
  gridLabel: string
  cols: number
  rows: number
  pairs: number
}

interface CardItem {
  id: number
  pairId: number
  icon: string
  name: string
  accent: string
  isFlipped: boolean
  isMatched: boolean
  justMatched: boolean
}

interface BestRecord {
  moves: number
  time: number
}

type BestRecordsMap = Record<DifficultyKey, BestRecord | null>

const STORAGE_KEY = 'bunors_memory_best'

const DIFFICULTIES: DifficultyConfig[] = [
  { key: 'easy', label: '轻松', gridLabel: '4×3', cols: 4, rows: 3, pairs: 6 },
  { key: 'classic', label: '经典', gridLabel: '4×4', cols: 4, rows: 4, pairs: 8 },
  { key: 'challenge', label: '挑战', gridLabel: '6×4', cols: 6, rows: 4, pairs: 12 },
]

const FESTIVE_POOL = [
  { pairId: 1, icon: '🎄', name: '圣诞树', accent: '#22c55e' },
  { pairId: 2, icon: '🎅', name: '圣诞老人', accent: '#ef4444' },
  { pairId: 3, icon: '🎁', name: '礼物盒', accent: '#f59e0b' },
  { pairId: 4, icon: '⛄', name: '雪人', accent: '#38bdf8' },
  { pairId: 5, icon: '🦌', name: '驯鹿', accent: '#d97706' },
  { pairId: 6, icon: '🔔', name: '金铃铛', accent: '#eab308' },
  { pairId: 7, icon: '❄️', name: '雪花', accent: '#60a5fa' },
  { pairId: 8, icon: '🧦', name: '圣诞袜', accent: '#f43f5e' },
  { pairId: 9, icon: '🕯️', name: '蜡烛', accent: '#fb923c' },
  { pairId: 10, icon: '⭐', name: '圣诞星', accent: '#facc15' },
  { pairId: 11, icon: '🍪', name: '姜饼人', accent: '#b45309' },
  { pairId: 12, icon: '🛷', name: '雪橇', accent: '#c084fc' },
]

const CONFETTI_COLORS = [
  '#ef4444',
  '#22c55e',
  '#facc15',
  '#38bdf8',
  '#f472b6',
  '#fb923c',
  '#ffffff',
]

const difficulty = ref<DifficultyKey>('classic')
const cards = ref<CardItem[]>([])
const flippedIndices = ref<number[]>([])
const isLocked = ref(false)
const moves = ref(0)
const combo = ref(0)
const maxCombo = ref(0)
const elapsedSeconds = ref(0)
const hasStarted = ref(false)
const isWon = ref(false)
const isNewRecord = ref(false)

const bestRecords = ref<BestRecordsMap>({
  easy: null,
  classic: null,
  challenge: null,
})

let timerId: ReturnType<typeof setInterval> | null = null
const pendingTimeouts = new Set<ReturnType<typeof setTimeout>>()

const currentConfig = computed(
  () => DIFFICULTIES.find((d) => d.key === difficulty.value) ?? DIFFICULTIES[1],
)

const matchedPairs = computed(() => cards.value.filter((c) => c.isMatched).length / 2)

const currentBest = computed(() => bestRecords.value[difficulty.value])

const formattedTime = computed(() => {
  const mins = Math.floor(elapsedSeconds.value / 60)
  const secs = elapsedSeconds.value % 60
  return `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`
})

const confettiPieces = Array.from({ length: 36 }, (_, i) => ({
  id: i,
  left: `${(i * 2.8 + (i % 5) * 3) % 100}%`,
  delay: `${(i % 9) * 0.12}s`,
  duration: `${2.2 + (i % 5) * 0.35}s`,
  color: CONFETTI_COLORS[i % CONFETTI_COLORS.length],
  size: `${6 + (i % 4) * 2}px`,
}))

function scheduleTimeout(fn: () => void, ms: number) {
  const id = setTimeout(() => {
    pendingTimeouts.delete(id)
    fn()
  }, ms)
  pendingTimeouts.add(id)
}

function clearPendingTimeouts() {
  pendingTimeouts.forEach((id) => clearTimeout(id))
  pendingTimeouts.clear()
}

function startTimer() {
  if (timerId !== null) return
  timerId = setInterval(() => {
    elapsedSeconds.value += 1
  }, 1000)
}

function stopTimer() {
  if (timerId !== null) {
    clearInterval(timerId)
    timerId = null
  }
}

function loadBestRecords() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    if (!raw) return
    const parsed = JSON.parse(raw) as Partial<BestRecordsMap>
    bestRecords.value = {
      easy: parsed.easy ?? null,
      classic: parsed.classic ?? null,
      challenge: parsed.challenge ?? null,
    }
  } catch {
    // Ignore malformed localStorage data
  }
}

function saveBestRecord(key: DifficultyKey, record: BestRecord) {
  const existing = bestRecords.value[key]
  const isBetter =
    !existing ||
    record.moves < existing.moves ||
    (record.moves === existing.moves && record.time < existing.time)

  if (isBetter) {
    bestRecords.value = {
      ...bestRecords.value,
      [key]: record,
    }
    isNewRecord.value = true
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(bestRecords.value))
    } catch {
      // Ignore storage quota errors
    }
  }
}

function shuffle<T>(list: T[]): T[] {
  const arr = [...list]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }
  return arr
}

function initGame(newDifficulty?: DifficultyKey) {
  if (newDifficulty) {
    difficulty.value = newDifficulty
  }
  stopTimer()
  clearPendingTimeouts()

  const pairsCount = currentConfig.value.pairs
  const selected = FESTIVE_POOL.slice(0, pairsCount)
  const deck = shuffle([...selected, ...selected]).map((item, idx) => ({
    id: idx,
    pairId: item.pairId,
    icon: item.icon,
    name: item.name,
    accent: item.accent,
    isFlipped: false,
    isMatched: false,
    justMatched: false,
  }))

  cards.value = deck
  flippedIndices.value = []
  isLocked.value = false
  moves.value = 0
  combo.value = 0
  maxCombo.value = 0
  elapsedSeconds.value = 0
  hasStarted.value = false
  isWon.value = false
  isNewRecord.value = false
}

function handleCardClick(index: number) {
  if (isLocked.value || isWon.value) return
  const card = cards.value[index]
  if (!card || card.isFlipped || card.isMatched) return

  if (!hasStarted.value) {
    hasStarted.value = true
    startTimer()
  }

  card.isFlipped = true
  flippedIndices.value.push(index)

  if (flippedIndices.value.length < 2) return

  moves.value += 1
  const [firstIdx, secondIdx] = flippedIndices.value
  const firstCard = cards.value[firstIdx]
  const secondCard = cards.value[secondIdx]

  if (firstCard.pairId === secondCard.pairId) {
    firstCard.isMatched = true
    secondCard.isMatched = true
    firstCard.justMatched = true
    secondCard.justMatched = true
    combo.value += 1
    if (combo.value > maxCombo.value) {
      maxCombo.value = combo.value
    }
    flippedIndices.value = []

    scheduleTimeout(() => {
      firstCard.justMatched = false
      secondCard.justMatched = false
    }, 700)

    if (matchedPairs.value === currentConfig.value.pairs) {
      stopTimer()
      isWon.value = true
      saveBestRecord(difficulty.value, {
        moves: moves.value,
        time: elapsedSeconds.value,
      })
    }
  } else {
    combo.value = 0
    isLocked.value = true
    scheduleTimeout(() => {
      firstCard.isFlipped = false
      secondCard.isFlipped = false
      flippedIndices.value = []
      isLocked.value = false
    }, 780)
  }
}

function formatRecord(record: BestRecord | null): string {
  if (!record) return '暂无记录'
  const mins = Math.floor(record.time / 60)
  const secs = record.time % 60
  return `${record.moves} 步 · ${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`
}

onMounted(() => {
  loadBestRecords()
  initGame()
})

onUnmounted(() => {
  stopTimer()
  clearPendingTimeouts()
})
</script>

<template>
  <div class="memory-game">
    <header class="game-header">
      <div class="title-block">
        <span class="title-badge">🎄 圣诞记忆翻翻乐</span>
        <h2 class="game-title">Festive Memory Match</h2>
      </div>

      <div class="difficulty-tabs" role="tablist" aria-label="游戏难度">
        <button
          v-for="diff in DIFFICULTIES"
          :key="diff.key"
          type="button"
          role="tab"
          :aria-selected="difficulty === diff.key"
          class="diff-btn"
          :class="{ active: difficulty === diff.key }"
          @click="initGame(diff.key)"
        >
          <span>{{ diff.label }}</span>
          <small>{{ diff.gridLabel }}</small>
        </button>
      </div>
    </header>

    <section class="stats-bar" aria-label="游戏数据">
      <div class="stat-pill">
        <span class="stat-label">⏱️ 用时</span>
        <strong class="stat-value">{{ formattedTime }}</strong>
      </div>
      <div class="stat-pill">
        <span class="stat-label">👣 步数</span>
        <strong class="stat-value">{{ moves }}</strong>
      </div>
      <div class="stat-pill" :class="{ 'combo-hot': combo >= 2 }">
        <span class="stat-label">🔥 连击</span>
        <strong class="stat-value">{{ combo }}x</strong>
      </div>
      <div class="stat-pill">
        <span class="stat-label">✨ 配对</span>
        <strong class="stat-value">{{ matchedPairs }} / {{ currentConfig.pairs }}</strong>
      </div>
      <div class="stat-pill best-pill">
        <span class="stat-label">🏆 最佳</span>
        <strong class="stat-value best-text">{{ formatRecord(currentBest) }}</strong>
      </div>
      <button type="button" class="reset-btn" @click="initGame()">
        🔄 重新开始
      </button>
    </section>

    <main
      class="board-grid"
      :style="{
        gridTemplateColumns: `repeat(${currentConfig.cols}, minmax(0, 1fr))`,
      }"
    >
      <button
        v-for="(card, index) in cards"
        :key="card.id"
        type="button"
        class="card-scene"
        :aria-label="card.isFlipped || card.isMatched ? card.name : '未翻开的圣诞卡片'"
        :disabled="card.isMatched"
        @click="handleCardClick(index)"
      >
        <div
          class="card-inner"
          :class="{
            'is-flipped': card.isFlipped || card.isMatched,
            'is-matched': card.isMatched,
            'just-matched': card.justMatched,
          }"
          :style="{ '--card-accent': card.accent }"
        >
          <div class="card-face card-back">
            <span class="back-star">❄️</span>
          </div>
          <div class="card-face card-front">
            <span class="card-icon">{{ card.icon }}</span>
            <span v-if="card.justMatched" class="sparkle-ring" aria-hidden="true">✨</span>
          </div>
        </div>
      </button>
    </main>

    <Transition name="fade">
      <div v-if="isWon" class="victory-overlay" role="dialog" aria-modal="true" aria-label="游戏胜利">
        <div class="confetti-layer" aria-hidden="true">
          <span
            v-for="piece in confettiPieces"
            :key="piece.id"
            class="confetti-piece"
            :style="{
              left: piece.left,
              animationDelay: piece.delay,
              animationDuration: piece.duration,
              backgroundColor: piece.color,
              width: piece.size,
              height: piece.size,
            }"
          />
        </div>

        <div class="victory-card">
          <div class="victory-emoji">🎉🎄🎁</div>
          <h3>圣诞配对大成功！</h3>
          <p v-if="isNewRecord" class="new-record-badge">🏆 刷新 {{ currentConfig.label }} 最佳记录！</p>

          <div class="victory-stats">
            <div>
              <span>总用时</span>
              <strong>{{ formattedTime }}</strong>
            </div>
            <div>
              <span>总步数</span>
              <strong>{{ moves }} 步</strong>
            </div>
            <div>
              <span>最高连击</span>
              <strong>{{ maxCombo }}x</strong>
            </div>
          </div>

          <button type="button" class="play-again-btn" @click="initGame()">
            ✨ 再玩一次 Play Again
          </button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.memory-game {
  position: relative;
  max-width: 760px;
  margin: 0 auto;
  padding: 20px;
  border-radius: 20px;
  background: radial-gradient(circle at top, #1b3a2b 0%, #0f1f1a 55%, #0a1214 100%);
  color: #f8fafc;
  box-shadow: 0 20px 45px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.08);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  overflow: hidden;
}

.game-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  margin-bottom: 16px;
}

.title-badge {
  display: inline-block;
  font-size: 12px;
  font-weight: 600;
  color: #fde047;
  background: rgba(250, 204, 21, 0.14);
  border: 1px solid rgba(250, 204, 21, 0.35);
  padding: 3px 10px;
  border-radius: 999px;
  margin-bottom: 4px;
}

.game-title {
  margin: 0;
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 0.3px;
  background: linear-gradient(90deg, #ffffff, #bbf7d0, #fde047);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.difficulty-tabs {
  display: flex;
  gap: 8px;
  background: rgba(15, 23, 42, 0.55);
  padding: 5px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.diff-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 6px 12px;
  border: none;
  border-radius: 8px;
  background: transparent;
  color: #cbd5e1;
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
  transition: all 0.2s ease;
}

.diff-btn small {
  font-size: 11px;
  font-weight: 400;
  opacity: 0.75;
}

.diff-btn:hover {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.08);
}

.diff-btn.active {
  background: linear-gradient(135deg, #dc2626, #b91c1c);
  color: #ffffff;
  box-shadow: 0 4px 12px rgba(220, 38, 38, 0.4);
}

.stats-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 18px;
}

.stat-pill {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 7px 11px;
  border-radius: 10px;
  background: rgba(15, 23, 42, 0.55);
  border: 1px solid rgba(255, 255, 255, 0.08);
  font-size: 13px;
}

.stat-label {
  color: #94a3b8;
}

.stat-value {
  color: #f8fafc;
  font-variant-numeric: tabular-nums;
}

.combo-hot {
  border-color: rgba(251, 146, 60, 0.65);
  background: rgba(234, 88, 12, 0.2);
  box-shadow: 0 0 12px rgba(251, 146, 60, 0.28);
}

.best-text {
  font-size: 12px;
  color: #fde047;
}

.reset-btn {
  margin-left: auto;
  padding: 8px 14px;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 10px;
  background: rgba(30, 41, 59, 0.8);
  color: #f8fafc;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.15s ease, background 0.2s ease;
}

.reset-btn:hover {
  background: rgba(51, 65, 85, 0.95);
  transform: translateY(-1px);
}

.board-grid {
  display: grid;
  gap: 12px;
  justify-items: stretch;
}

.card-scene {
  perspective: 1000px;
  aspect-ratio: 1 / 1;
  width: 100%;
  padding: 0;
  border: none;
  background: transparent;
  cursor: pointer;
}

.card-scene:disabled {
  cursor: default;
}

.card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
  transition: transform 0.52s cubic-bezier(0.22, 1, 0.36, 1);
}

.card-inner.is-flipped {
  transform: rotateY(180deg);
}

.card-face {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 14px;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  user-select: none;
}

.card-back {
  background: linear-gradient(145deg, #991b1b, #7f1d1d);
  border: 2px solid rgba(250, 204, 21, 0.35);
  box-shadow: 0 6px 14px rgba(0, 0, 0, 0.35), inset 0 0 18px rgba(250, 204, 21, 0.12);
}

.card-scene:hover:not(:disabled) .card-back {
  border-color: rgba(250, 204, 21, 0.75);
  box-shadow: 0 8px 18px rgba(0, 0, 0, 0.45), 0 0 14px rgba(250, 204, 21, 0.25);
}

.back-star {
  font-size: clamp(22px, 4vw, 32px);
  filter: drop-shadow(0 2px 6px rgba(255, 255, 255, 0.35));
}

.card-front {
  transform: rotateY(180deg);
  background: linear-gradient(145deg, #1e293b, #0f172a);
  border: 2px solid var(--card-accent, #38bdf8);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4), 0 0 14px color-mix(in srgb, var(--card-accent) 35%, transparent);
}

.card-inner.is-matched .card-front {
  background: linear-gradient(145deg, #14532d, #0f172a);
  border-color: #4ade80;
  box-shadow: 0 0 18px rgba(74, 222, 128, 0.45);
}

.card-inner.just-matched .card-front {
  animation: match-pop 0.65s ease;
}

.card-icon {
  font-size: clamp(28px, 5vw, 44px);
  filter: drop-shadow(0 0 10px color-mix(in srgb, var(--card-accent) 60%, transparent));
}

.sparkle-ring {
  position: absolute;
  top: 6px;
  right: 8px;
  font-size: 16px;
  animation: sparkle-fade 0.7s ease forwards;
}

@keyframes match-pop {
  0% {
    transform: rotateY(180deg) scale(1);
  }
  45% {
    transform: rotateY(180deg) scale(1.08);
  }
  100% {
    transform: rotateY(180deg) scale(1);
  }
}

@keyframes sparkle-fade {
  0% {
    opacity: 0;
    transform: scale(0.5) rotate(0deg);
  }
  40% {
    opacity: 1;
    transform: scale(1.2) rotate(20deg);
  }
  100% {
    opacity: 0;
    transform: scale(1.4) rotate(45deg);
  }
}

.victory-overlay {
  position: absolute;
  inset: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(6, 12, 16, 0.82);
  backdrop-filter: blur(6px);
}

.confetti-layer {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.confetti-piece {
  position: absolute;
  top: -12px;
  border-radius: 2px;
  opacity: 0.9;
  animation: confetti-fall linear infinite;
}

@keyframes confetti-fall {
  0% {
    transform: translateY(-10px) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(560px) rotate(540deg);
    opacity: 0;
  }
}

.victory-card {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 380px;
  padding: 28px 24px;
  border-radius: 20px;
  text-align: center;
  background: linear-gradient(160deg, #1e293b, #0f172a);
  border: 1px solid rgba(250, 204, 21, 0.45);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), 0 0 30px rgba(250, 204, 21, 0.18);
}

.victory-emoji {
  font-size: 38px;
  margin-bottom: 8px;
}

.victory-card h3 {
  margin: 0 0 8px;
  font-size: 22px;
  color: #fde047;
}

.new-record-badge {
  display: inline-block;
  margin: 0 0 14px;
  padding: 4px 12px;
  border-radius: 999px;
  background: rgba(250, 204, 21, 0.18);
  color: #fde047;
  font-size: 13px;
  font-weight: 600;
}

.victory-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin: 16px 0 22px;
  padding: 12px;
  border-radius: 12px;
  background: rgba(15, 23, 42, 0.65);
}

.victory-stats span {
  display: block;
  font-size: 12px;
  color: #94a3b8;
  margin-bottom: 4px;
}

.victory-stats strong {
  font-size: 16px;
  color: #f8fafc;
}

.play-again-btn {
  width: 100%;
  padding: 12px 18px;
  border: none;
  border-radius: 12px;
  background: linear-gradient(135deg, #16a34a, #15803d);
  color: #ffffff;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 6px 18px rgba(22, 163, 74, 0.4);
  transition: transform 0.15s ease, filter 0.2s ease;
}

.play-again-btn:hover {
  transform: translateY(-1px);
  filter: brightness(1.08);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 540px) {
  .memory-game {
    padding: 14px;
  }

  .board-grid {
    gap: 8px;
  }

  .reset-btn {
    margin-left: 0;
    width: 100%;
  }
}
</style>
