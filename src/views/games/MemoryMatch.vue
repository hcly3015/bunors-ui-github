<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, type Component } from 'vue'
import {
  Award,
  Bell,
  CheckCircle2,
  Clock,
  Coffee,
  Compass,
  Crown,
  Flame,
  Footprints,
  Gift,
  Heart,
  Music,
  RotateCcw,
  Snowflake,
  Sparkles,
  Star,
  TreePine,
  Trophy
} from 'lucide-vue-next'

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
  icon: Component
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

const FESTIVE_POOL: { pairId: number; icon: Component; name: string; accent: string }[] = [
  { pairId: 1, icon: TreePine, name: '冬青松', accent: '#1f4437' },
  { pairId: 2, icon: Gift, name: '礼盒', accent: '#c84b31' },
  { pairId: 3, icon: Snowflake, name: '雪花', accent: '#2b5b7a' },
  { pairId: 4, icon: Bell, name: '金铃', accent: '#b8821d' },
  { pairId: 5, icon: Star, name: '星辰', accent: '#a66b1e' },
  { pairId: 6, icon: Flame, name: '壁炉', accent: '#b8432e' },
  { pairId: 7, icon: Coffee, name: '热饮', accent: '#6d4c3d' },
  { pairId: 8, icon: Heart, name: '暖意', accent: '#a83c4b' },
  { pairId: 9, icon: Music, name: '乐章', accent: '#3d5a58' },
  { pairId: 10, icon: Compass, name: '北极星', accent: '#374761' },
  { pairId: 11, icon: Crown, name: '桂冠', accent: '#8c6222' },
  { pairId: 12, icon: Sparkles, name: '霜花', accent: '#4b6b52' },
]

const CONFETTI_COLORS = [
  '#c84b31',
  '#1f4437',
  '#c9942c',
  '#2b5b7a',
  '#4b6b52',
  '#141413',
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

const confettiPieces = Array.from({ length: 30 }, (_, i) => ({
  id: i,
  left: `${(i * 3.3 + (i % 5) * 3) % 100}%`,
  delay: `${(i % 8) * 0.14}s`,
  duration: `${2.2 + (i % 5) * 0.35}s`,
  color: CONFETTI_COLORS[i % CONFETTI_COLORS.length],
  size: `${6 + (i % 3) * 2}px`,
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
    }, 650)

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
    }, 760)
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
        <p class="title-kicker">WINTER MEMORY EDITION</p>
        <h1 class="game-title">节日记忆翻牌</h1>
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
        <Clock :size="14" :stroke-width="1.8" class="stat-icon" aria-hidden="true" />
        <span class="stat-label">用时</span>
        <strong class="stat-value">{{ formattedTime }}</strong>
      </div>
      <div class="stat-pill">
        <Footprints :size="14" :stroke-width="1.8" class="stat-icon" aria-hidden="true" />
        <span class="stat-label">步数</span>
        <strong class="stat-value">{{ moves }}</strong>
      </div>
      <div class="stat-pill" :class="{ 'combo-hot': combo >= 2 }">
        <Flame :size="14" :stroke-width="1.8" class="stat-icon" aria-hidden="true" />
        <span class="stat-label">连击</span>
        <strong class="stat-value">{{ combo }}x</strong>
      </div>
      <div class="stat-pill">
        <CheckCircle2 :size="14" :stroke-width="1.8" class="stat-icon" aria-hidden="true" />
        <span class="stat-label">配对</span>
        <strong class="stat-value">{{ matchedPairs }} / {{ currentConfig.pairs }}</strong>
      </div>
      <div class="stat-pill">
        <Trophy :size="14" :stroke-width="1.8" class="stat-icon stat-icon--best" aria-hidden="true" />
        <span class="stat-label">最佳</span>
        <strong class="stat-value best-text">{{ formatRecord(currentBest) }}</strong>
      </div>
      <button type="button" class="reset-btn" @click="initGame()">
        <RotateCcw :size="14" :stroke-width="1.9" aria-hidden="true" />
        <span>重新开始</span>
      </button>
    </section>

    <div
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
        :aria-label="card.isFlipped || card.isMatched ? card.name : '未翻开的卡片'"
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
            <div class="card-back-frame">
              <Snowflake :size="22" :stroke-width="1.6" aria-hidden="true" />
            </div>
          </div>
          <div class="card-face card-front">
            <component :is="card.icon" :size="28" :stroke-width="1.75" class="card-glyph" aria-hidden="true" />
            <span class="card-name">{{ card.name }}</span>
          </div>
        </div>
      </button>
    </div>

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
          <div class="victory-badge">
            <Award :size="24" :stroke-width="1.8" aria-hidden="true" />
          </div>
          <h3>配对完成</h3>
          <p v-if="isNewRecord" class="new-record-badge">刷新「{{ currentConfig.label }}」难度最佳记录</p>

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
            <RotateCcw :size="15" :stroke-width="1.9" aria-hidden="true" />
            <span>再来一局</span>
          </button>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.memory-game {
  position: relative;
  width: 100%;
  max-width: 780px;
  margin: 0 auto;
  padding: 24px;
  border-radius: var(--radius-lg);
  background-color: var(--bg-card);
  border: 1px solid var(--border);
  box-shadow: var(--shadow-sm);
  color: var(--ink-primary);
  overflow: hidden;
}

.game-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding-bottom: 16px;
  margin-bottom: 16px;
  border-bottom: 1px solid var(--border);
}

.title-kicker {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--pine);
  margin-bottom: 4px;
}

.game-title {
  margin: 0;
  font-size: 24px;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--ink-primary);
}

.difficulty-tabs {
  display: flex;
  gap: 4px;
  padding: 4px;
  border-radius: var(--radius-md);
  background-color: var(--bg-subtle);
  border: 1px solid var(--border);
}

.diff-btn {
  display: flex;
  align-items: baseline;
  gap: 6px;
  padding: 6px 12px;
  border: none;
  border-radius: var(--radius-sm);
  background: transparent;
  color: var(--ink-secondary);
  cursor: pointer;
  font-size: 13px;
  font-weight: 600;
  transition: background-color var(--dur-fast) var(--ease-out),
    color var(--dur-fast) var(--ease-out);
}

.diff-btn small {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 500;
  opacity: 0.75;
}

.diff-btn:hover {
  color: var(--ink-primary);
}

.diff-btn.active {
  background-color: var(--ink-primary);
  color: #ffffff;
}

.stats-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}

.stat-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 7px 11px;
  border-radius: var(--radius-sm);
  background-color: var(--bg-paper);
  border: 1px solid var(--border);
  font-size: 13px;
}

.stat-icon {
  color: var(--ink-muted);
}

.stat-icon--best {
  color: var(--accent);
}

.stat-label {
  color: var(--ink-secondary);
}

.stat-value {
  font-family: var(--font-mono);
  color: var(--ink-primary);
  font-variant-numeric: tabular-nums;
}

.combo-hot {
  border-color: var(--accent-border);
  background-color: var(--accent-soft);
}

.combo-hot .stat-icon,
.combo-hot .stat-value {
  color: var(--accent);
}

.best-text {
  font-size: 12px;
}

.reset-btn {
  margin-left: auto;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border: 1px solid var(--ink-primary);
  border-radius: var(--radius-sm);
  background-color: var(--ink-primary);
  color: #ffffff;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out);
}

.reset-btn:hover {
  background-color: var(--accent);
  border-color: var(--accent);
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
  transition: transform 0.48s var(--ease-out);
}

.card-inner.is-flipped {
  transform: rotateY(180deg);
}

.card-face {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border-radius: var(--radius-md);
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  user-select: none;
}

.card-back {
  background-color: var(--pine);
  border: 1px solid #163228;
  padding: 8px;
  box-shadow: var(--shadow-xs);
  transition: background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out);
}

.card-back-frame {
  width: 100%;
  height: 100%;
  border-radius: 6px;
  border: 1px solid rgba(245, 243, 238, 0.22);
  display: grid;
  place-items: center;
  color: rgba(245, 243, 238, 0.8);
}

.card-scene:hover:not(:disabled) .card-back {
  background-color: #265444;
  border-color: var(--ink-primary);
}

.card-front {
  transform: rotateY(180deg);
  background-color: var(--bg-paper);
  border: 1.5px solid var(--card-accent, var(--ink-primary));
  color: var(--card-accent, var(--ink-primary));
  box-shadow: var(--shadow-xs);
}

.card-inner.is-matched .card-front {
  background-color: var(--pine-soft);
  border-color: var(--pine);
  color: var(--pine);
}

.card-inner.just-matched .card-front {
  animation: match-pop 0.55s var(--ease-out);
}

.card-glyph {
  flex-shrink: 0;
}

.card-name {
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-secondary);
}

@keyframes match-pop {
  0% {
    transform: rotateY(180deg) scale(1);
  }
  45% {
    transform: rotateY(180deg) scale(1.06);
  }
  100% {
    transform: rotateY(180deg) scale(1);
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
  background-color: rgba(245, 243, 238, 0.88);
  backdrop-filter: blur(5px);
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
  opacity: 0.85;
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
  max-width: 360px;
  padding: 28px 24px;
  border-radius: var(--radius-lg);
  text-align: center;
  background-color: var(--bg-card);
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow-md);
}

.victory-badge {
  width: 48px;
  height: 48px;
  margin: 0 auto 12px;
  border-radius: var(--radius-md);
  background-color: var(--accent-soft);
  color: var(--accent);
  display: grid;
  place-items: center;
}

.victory-card h3 {
  margin: 0 0 8px;
  font-size: 22px;
  font-weight: 700;
  color: var(--ink-primary);
}

.new-record-badge {
  display: inline-block;
  margin: 0 0 12px;
  padding: 4px 12px;
  border-radius: var(--radius-pill);
  background-color: var(--pine-soft);
  color: var(--pine);
  font-size: 12px;
  font-weight: 600;
}

.victory-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin: 16px 0 20px;
  padding: 12px;
  border-radius: var(--radius-md);
  background-color: var(--bg-paper);
  border: 1px solid var(--border);
}

.victory-stats span {
  display: block;
  font-size: 12px;
  color: var(--ink-muted);
  margin-bottom: 4px;
}

.victory-stats strong {
  font-family: var(--font-mono);
  font-size: 15px;
  color: var(--ink-primary);
}

.play-again-btn {
  width: 100%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 11px 18px;
  border: none;
  border-radius: var(--radius-sm);
  background-color: var(--ink-primary);
  color: #ffffff;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out);
}

.play-again-btn:hover {
  background-color: var(--accent);
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 600px) {
  .memory-game {
    padding: 16px;
  }

  .board-grid {
    gap: 8px;
  }

  .card-name {
    display: none;
  }

  .reset-btn {
    margin-left: 0;
  }
}
</style>
