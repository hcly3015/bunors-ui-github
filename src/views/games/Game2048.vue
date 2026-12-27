<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

type Direction = 'up' | 'down' | 'left' | 'right'

interface Tile {
  id: number
  value: number
  isNew?: boolean
  isMerged?: boolean
}

interface Snapshot {
  grid: (Tile | null)[][]
  score: number
}

const BEST_SCORE_KEY = 'bunors_2048_best'
const GRID_SIZE = 4

let nextTileId = 1

const grid = ref<(Tile | null)[][]>(createEmptyGrid())
const score = ref(0)
const bestScore = ref(loadBestScore())
const prevSnapshot = ref<Snapshot | null>(null)
const hasWon = ref(false)
const endlessMode = ref(false)
const isGameOver = ref(false)

// Pointer / Touch swipe state
const dragStart = ref<{ x: number; y: number } | null>(null)

const showVictoryOverlay = computed(() => hasWon.value && !endlessMode.value)
const canUndo = computed(() => prevSnapshot.value !== null)

function createEmptyGrid(): (Tile | null)[][] {
  return Array.from({ length: GRID_SIZE }, () =>
    Array.from({ length: GRID_SIZE }, () => null)
  )
}

function cloneGrid(source: (Tile | null)[][]): (Tile | null)[][] {
  return source.map((row) =>
    row.map((cell) => (cell ? { id: cell.id, value: cell.value } : null))
  )
}

function loadBestScore(): number {
  try {
    const raw = localStorage.getItem(BEST_SCORE_KEY)
    const parsed = raw ? parseInt(raw, 10) : 0
    return Number.isFinite(parsed) && parsed > 0 ? parsed : 0
  } catch {
    return 0
  }
}

function saveBestScore(value: number): void {
  try {
    localStorage.setItem(BEST_SCORE_KEY, String(value))
  } catch {
    // Ignore storage errors
  }
}

function spawnTile(targetGrid: (Tile | null)[][]): boolean {
  const empty: { r: number; c: number }[] = []
  for (let r = 0; r < GRID_SIZE; r++) {
    for (let c = 0; c < GRID_SIZE; c++) {
      if (!targetGrid[r][c]) {
        empty.push({ r, c })
      }
    }
  }
  if (empty.length === 0) return false
  const { r, c } = empty[Math.floor(Math.random() * empty.length)]
  targetGrid[r][c] = {
    id: nextTileId++,
    value: Math.random() < 0.9 ? 2 : 4,
    isNew: true,
  }
  return true
}

function checkGameOver(targetGrid: (Tile | null)[][]): boolean {
  for (let r = 0; r < GRID_SIZE; r++) {
    for (let c = 0; c < GRID_SIZE; c++) {
      const current = targetGrid[r][c]
      if (!current) return false
      if (r + 1 < GRID_SIZE && targetGrid[r + 1][c]?.value === current.value) {
        return false
      }
      if (c + 1 < GRID_SIZE && targetGrid[r][c + 1]?.value === current.value) {
        return false
      }
    }
  }
  return true
}

function slideLine(line: (Tile | null)[]): {
  result: (Tile | null)[]
  gained: number
  moved: boolean
  reached2048: boolean
} {
  const nonEmpty = line.filter((t): t is Tile => t !== null)
  const merged: Tile[] = []
  let gained = 0
  let reached2048 = false

  for (let i = 0; i < nonEmpty.length; i++) {
    const curr = nonEmpty[i]
    const next = nonEmpty[i + 1]
    if (next && curr.value === next.value) {
      const newValue = curr.value * 2
      gained += newValue
      if (newValue === 2048) reached2048 = true
      merged.push({
        id: nextTileId++,
        value: newValue,
        isMerged: true,
      })
      i++
    } else {
      merged.push({
        id: curr.id,
        value: curr.value,
      })
    }
  }

  const result: (Tile | null)[] = Array.from({ length: GRID_SIZE }, (_, idx) =>
    idx < merged.length ? merged[idx] : null
  )

  const moved = line.some((cell, idx) => {
    const res = result[idx]
    if (!cell && !res) return false
    if (!cell || !res) return true
    return cell.value !== res.value || cell.id !== res.id
  })

  return { result, gained, moved, reached2048 }
}

function move(direction: Direction): void {
  if (isGameOver.value || showVictoryOverlay.value) return

  const working = cloneGrid(grid.value)
  let anyMoved = false
  let totalGained = 0
  let hit2048 = false

  if (direction === 'left' || direction === 'right') {
    for (let r = 0; r < GRID_SIZE; r++) {
      const row = working[r]
      const ordered = direction === 'right' ? [...row].reverse() : [...row]
      const { result, gained, moved, reached2048 } = slideLine(ordered)
      if (moved) anyMoved = true
      totalGained += gained
      if (reached2048) hit2048 = true
      working[r] = direction === 'right' ? result.reverse() : result
    }
  } else {
    for (let c = 0; c < GRID_SIZE; c++) {
      const col = Array.from({ length: GRID_SIZE }, (_, r) => working[r][c])
      const ordered = direction === 'down' ? [...col].reverse() : [...col]
      const { result, gained, moved, reached2048 } = slideLine(ordered)
      if (moved) anyMoved = true
      totalGained += gained
      if (reached2048) hit2048 = true
      const finalCol = direction === 'down' ? result.reverse() : result
      for (let r = 0; r < GRID_SIZE; r++) {
        working[r][c] = finalCol[r]
      }
    }
  }

  if (!anyMoved) return

  prevSnapshot.value = {
    grid: cloneGrid(grid.value),
    score: score.value,
  }

  spawnTile(working)
  grid.value = working
  score.value += totalGained

  if (score.value > bestScore.value) {
    bestScore.value = score.value
    saveBestScore(bestScore.value)
  }

  if (hit2048 && !hasWon.value) {
    hasWon.value = true
  }

  isGameOver.value = checkGameOver(working)
}

function undoMove(): void {
  if (!prevSnapshot.value) return
  grid.value = cloneGrid(prevSnapshot.value.grid)
  score.value = prevSnapshot.value.score
  prevSnapshot.value = null
  isGameOver.value = false
}

function newGame(): void {
  const fresh = createEmptyGrid()
  spawnTile(fresh)
  spawnTile(fresh)
  grid.value = fresh
  score.value = 0
  prevSnapshot.value = null
  hasWon.value = false
  endlessMode.value = false
  isGameOver.value = false
}

function continueEndless(): void {
  endlessMode.value = true
}

function handleKeyDown(e: KeyboardEvent): void {
  const key = e.key
  let dir: Direction | null = null

  if (key === 'ArrowUp' || key === 'w' || key === 'W') dir = 'up'
  else if (key === 'ArrowDown' || key === 's' || key === 'S') dir = 'down'
  else if (key === 'ArrowLeft' || key === 'a' || key === 'A') dir = 'left'
  else if (key === 'ArrowRight' || key === 'd' || key === 'D') dir = 'right'

  if (dir) {
    e.preventDefault()
    move(dir)
  }
}

function onPointerDown(e: PointerEvent): void {
  dragStart.value = { x: e.clientX, y: e.clientY }
}

function onPointerUp(e: PointerEvent): void {
  if (!dragStart.value) return
  const dx = e.clientX - dragStart.value.x
  const dy = e.clientY - dragStart.value.y
  dragStart.value = null

  const threshold = 24
  if (Math.abs(dx) < threshold && Math.abs(dy) < threshold) return

  if (Math.abs(dx) > Math.abs(dy)) {
    move(dx > 0 ? 'right' : 'left')
  } else {
    move(dy > 0 ? 'down' : 'up')
  }
}

function tileClass(value: number): string {
  if (value <= 2048) return `tile-${value}`
  return 'tile-super'
}

onMounted(() => {
  newGame()
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})
</script>

<template>
  <div class="aurora-2048">
    <div class="aurora-bg" aria-hidden="true"></div>

    <div class="game-shell">
      <header class="game-header">
        <div class="title-block">
          <h1 class="game-title">2048</h1>
          <p class="game-subtitle">NEON AURORA</p>
        </div>

        <div class="scores-row">
          <div class="score-card">
            <span class="score-label">SCORE</span>
            <span class="score-value">{{ score }}</span>
          </div>
          <div class="score-card score-card--best">
            <span class="score-label">BEST</span>
            <span class="score-value">{{ bestScore }}</span>
          </div>
        </div>
      </header>

      <div class="controls-bar">
        <button
          type="button"
          class="aurora-btn aurora-btn--secondary"
          :disabled="!canUndo"
          @click="undoMove"
        >
          撤销一步
        </button>
        <button
          type="button"
          class="aurora-btn aurora-btn--primary"
          @click="newGame"
        >
          新游戏
        </button>
      </div>

      <div
        class="board-wrapper"
        @pointerdown="onPointerDown"
        @pointerup="onPointerUp"
      >
        <div class="board-grid">
          <template v-for="(row, rIdx) in grid" :key="rIdx">
            <div
              v-for="(cell, cIdx) in row"
              :key="`${rIdx}-${cIdx}`"
              class="board-cell"
            >
              <div
                v-if="cell"
                :key="cell.id"
                class="tile"
                :class="[
                  tileClass(cell.value),
                  { 'tile--new': cell.isNew, 'tile--merged': cell.isMerged }
                ]"
              >
                {{ cell.value }}
              </div>
            </div>
          </template>
        </div>

        <!-- Victory Overlay -->
        <div v-if="showVictoryOverlay" class="board-overlay board-overlay--win">
          <div class="overlay-card">
            <h2 class="overlay-title">达成 2048！</h2>
            <p class="overlay-desc">极光能量已满格，是否继续挑战更高分数？</p>
            <div class="overlay-actions">
              <button
                type="button"
                class="aurora-btn aurora-btn--primary"
                @click="continueEndless"
              >
                继续无尽模式
              </button>
              <button
                type="button"
                class="aurora-btn aurora-btn--secondary"
                @click="newGame"
              >
                重新开始
              </button>
            </div>
          </div>
        </div>

        <!-- Game Over Overlay -->
        <div v-else-if="isGameOver" class="board-overlay board-overlay--over">
          <div class="overlay-card">
            <h2 class="overlay-title">游戏结束</h2>
            <p class="overlay-desc">当前得分：{{ score }}</p>
            <div class="overlay-actions">
              <button
                type="button"
                class="aurora-btn aurora-btn--primary"
                @click="newGame"
              >
                再来一局
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Clickable Directional Pad -->
      <div class="dpad" aria-label="方向控制">
        <button
          type="button"
          class="dpad-btn dpad-up"
          aria-label="向上"
          @click="move('up')"
        >
          ▲
        </button>
        <div class="dpad-middle">
          <button
            type="button"
            class="dpad-btn"
            aria-label="向左"
            @click="move('left')"
          >
            ◀
          </button>
          <button
            type="button"
            class="dpad-btn"
            aria-label="向下"
            @click="move('down')"
          >
            ▼
          </button>
          <button
            type="button"
            class="dpad-btn"
            aria-label="向右"
            @click="move('right')"
          >
            ▶
          </button>
        </div>
      </div>

      <p class="hint-text">支持方向键 / WASD、触屏滑动、鼠标拖拽或点击方向键</p>
    </div>
  </div>
</template>

<style scoped>
.aurora-2048 {
  position: relative;
  min-height: 100%;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px 16px;
  background: #060914;
  color: #e8f1ff;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  overflow: hidden;
  user-select: none;
  box-sizing: border-box;
}

.aurora-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 20% 20%, rgba(16, 185, 129, 0.16), transparent 45%),
    radial-gradient(circle at 80% 25%, rgba(56, 189, 248, 0.18), transparent 45%),
    radial-gradient(circle at 50% 85%, rgba(168, 85, 247, 0.18), transparent 50%);
  pointer-events: none;
}

.game-shell {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 440px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.game-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.game-title {
  margin: 0;
  font-size: 2.5rem;
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.03em;
  background: linear-gradient(135deg, #34d399, #38bdf8, #c084fc);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 24px rgba(56, 189, 248, 0.25);
}

.game-subtitle {
  margin: 4px 0 0;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.22em;
  color: #7dd3fc;
  opacity: 0.85;
}

.scores-row {
  display: flex;
  gap: 10px;
}

.score-card {
  min-width: 82px;
  padding: 8px 14px;
  border-radius: 12px;
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(56, 189, 248, 0.25);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
  display: flex;
  flex-direction: column;
  align-items: center;
  backdrop-filter: blur(10px);
}

.score-card--best {
  border-color: rgba(192, 132, 252, 0.35);
}

.score-label {
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  color: #94a3b8;
}

.score-value {
  font-size: 1.25rem;
  font-weight: 800;
  color: #f8fafc;
}

.controls-bar {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}

.aurora-btn {
  padding: 9px 16px;
  border-radius: 10px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid transparent;
  transition: transform 0.15s ease, box-shadow 0.2s ease, opacity 0.2s ease;
}

.aurora-btn:active:not(:disabled) {
  transform: scale(0.96);
}

.aurora-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.aurora-btn--primary {
  background: linear-gradient(135deg, #06b6d4, #8b5cf6);
  color: #ffffff;
  box-shadow: 0 0 18px rgba(56, 189, 248, 0.35);
}

.aurora-btn--primary:hover:not(:disabled) {
  box-shadow: 0 0 24px rgba(139, 92, 246, 0.55);
}

.aurora-btn--secondary {
  background: rgba(30, 41, 59, 0.8);
  color: #e2e8f0;
  border-color: rgba(148, 163, 184, 0.3);
}

.aurora-btn--secondary:hover:not(:disabled) {
  border-color: rgba(56, 189, 248, 0.6);
  box-shadow: 0 0 14px rgba(56, 189, 248, 0.2);
}

.board-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 1;
  padding: 12px;
  border-radius: 18px;
  background: rgba(15, 23, 42, 0.78);
  border: 1px solid rgba(56, 189, 248, 0.28);
  box-shadow:
    0 12px 40px rgba(0, 0, 0, 0.55),
    inset 0 0 24px rgba(56, 189, 248, 0.08);
  backdrop-filter: blur(12px);
  touch-action: none;
  box-sizing: border-box;
}

.board-grid {
  width: 100%;
  height: 100%;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(4, 1fr);
  gap: 10px;
}

.board-cell {
  position: relative;
  border-radius: 12px;
  background: rgba(30, 41, 59, 0.55);
  border: 1px solid rgba(148, 163, 184, 0.1);
}

.tile {
  width: 100%;
  height: 100%;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.75rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  transition: transform 0.12s ease;
}

.tile--new {
  animation: tile-pop-in 0.18s ease-out;
}

.tile--merged {
  animation: tile-merge-pop 0.22s ease-out;
}

@keyframes tile-pop-in {
  0% {
    transform: scale(0.4);
    opacity: 0.2;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes tile-merge-pop {
  0% {
    transform: scale(0.85);
  }
  50% {
    transform: scale(1.14);
  }
  100% {
    transform: scale(1);
  }
}

/* Distinct Neon Aurora palette per tile value */
.tile-2 {
  background: rgba(30, 58, 138, 0.65);
  color: #bae6fd;
  border: 1px solid rgba(56, 189, 248, 0.45);
  box-shadow: 0 0 12px rgba(56, 189, 248, 0.2);
}

.tile-4 {
  background: rgba(15, 118, 110, 0.7);
  color: #a7f3d0;
  border: 1px solid rgba(52, 211, 153, 0.5);
  box-shadow: 0 0 14px rgba(52, 211, 153, 0.28);
}

.tile-8 {
  background: linear-gradient(135deg, #0284c7, #0d9488);
  color: #ffffff;
  box-shadow: 0 0 16px rgba(14, 165, 233, 0.45);
}

.tile-16 {
  background: linear-gradient(135deg, #2563eb, #06b6d4);
  color: #ffffff;
  box-shadow: 0 0 18px rgba(37, 99, 235, 0.5);
}

.tile-32 {
  background: linear-gradient(135deg, #4f46e5, #0ea5e9);
  color: #ffffff;
  box-shadow: 0 0 20px rgba(79, 70, 229, 0.55);
}

.tile-64 {
  background: linear-gradient(135deg, #7c3aed, #2563eb);
  color: #ffffff;
  box-shadow: 0 0 22px rgba(124, 58, 237, 0.6);
}

.tile-128 {
  background: linear-gradient(135deg, #9333ea, #ec4899);
  color: #ffffff;
  font-size: 1.5rem;
  box-shadow: 0 0 24px rgba(236, 72, 153, 0.55);
}

.tile-256 {
  background: linear-gradient(135deg, #db2777, #f43f5e);
  color: #ffffff;
  font-size: 1.5rem;
  box-shadow: 0 0 26px rgba(244, 63, 94, 0.6);
}

.tile-512 {
  background: linear-gradient(135deg, #ea580c, #ec4899);
  color: #ffffff;
  font-size: 1.5rem;
  box-shadow: 0 0 28px rgba(234, 88, 12, 0.6);
}

.tile-1024 {
  background: linear-gradient(135deg, #eab308, #f97316);
  color: #ffffff;
  font-size: 1.25rem;
  box-shadow: 0 0 30px rgba(234, 179, 8, 0.65);
}

.tile-2048 {
  background: linear-gradient(135deg, #10b981, #06b6d4, #a855f7);
  color: #ffffff;
  font-size: 1.25rem;
  box-shadow: 0 0 36px rgba(52, 211, 153, 0.85);
}

.tile-super {
  background: linear-gradient(135deg, #f43f5e, #a855f7, #38bdf8);
  color: #ffffff;
  font-size: 1.15rem;
  box-shadow: 0 0 38px rgba(168, 85, 247, 0.9);
}

.board-overlay {
  position: absolute;
  inset: 0;
  border-radius: 18px;
  background: rgba(6, 9, 20, 0.82);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  z-index: 10;
}

.overlay-card {
  text-align: center;
  max-width: 300px;
}

.overlay-title {
  margin: 0 0 8px;
  font-size: 1.75rem;
  font-weight: 800;
  background: linear-gradient(135deg, #34d399, #38bdf8, #c084fc);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.overlay-desc {
  margin: 0 0 18px;
  font-size: 0.95rem;
  color: #cbd5e1;
}

.overlay-actions {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.dpad {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  margin-top: 4px;
}

.dpad-middle {
  display: flex;
  gap: 6px;
}

.dpad-btn {
  width: 48px;
  height: 40px;
  border-radius: 10px;
  border: 1px solid rgba(56, 189, 248, 0.3);
  background: rgba(15, 23, 42, 0.8);
  color: #7dd3fc;
  font-size: 1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s ease, transform 0.1s ease, box-shadow 0.15s ease;
}

.dpad-btn:hover {
  background: rgba(30, 41, 59, 0.95);
  box-shadow: 0 0 12px rgba(56, 189, 248, 0.3);
}

.dpad-btn:active {
  transform: scale(0.94);
}

.hint-text {
  margin: 0;
  text-align: center;
  font-size: 0.75rem;
  color: #64748b;
}
</style>
