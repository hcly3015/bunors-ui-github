<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import {
  ArrowDown,
  ArrowLeft,
  ArrowRight,
  ArrowUp,
  RotateCcw,
  Undo2
} from 'lucide-vue-next'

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
  <div class="game-2048">
    <div class="game-shell">
      <header class="game-header">
        <div class="title-block">
          <h1 class="game-title">2048</h1>
          <p class="game-subtitle">EDITION 4×4</p>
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
        <p class="controls-note">合并相同数字，合成 2048</p>
        <div class="controls-actions">
          <button
            type="button"
            class="ctrl-btn ctrl-btn--secondary"
            :disabled="!canUndo"
            @click="undoMove"
          >
            <Undo2 :size="14" :stroke-width="1.9" aria-hidden="true" />
            <span>撤销</span>
          </button>
          <button
            type="button"
            class="ctrl-btn ctrl-btn--primary"
            @click="newGame"
          >
            <RotateCcw :size="14" :stroke-width="1.9" aria-hidden="true" />
            <span>新游戏</span>
          </button>
        </div>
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
        <div v-if="showVictoryOverlay" class="board-overlay" role="dialog" aria-modal="true">
          <div class="overlay-card">
            <p class="overlay-kicker">MILESTONE REACHED</p>
            <h2 class="overlay-title">达成 2048</h2>
            <p class="overlay-desc">当前得分 {{ score }}，是否继续挑战更高纪录？</p>
            <div class="overlay-actions">
              <button
                type="button"
                class="ctrl-btn ctrl-btn--primary"
                @click="continueEndless"
              >
                继续无尽模式
              </button>
              <button
                type="button"
                class="ctrl-btn ctrl-btn--secondary"
                @click="newGame"
              >
                重新开始
              </button>
            </div>
          </div>
        </div>

        <!-- Game Over Overlay -->
        <div v-else-if="isGameOver" class="board-overlay" role="dialog" aria-modal="true">
          <div class="overlay-card">
            <p class="overlay-kicker">NO MORE MOVES</p>
            <h2 class="overlay-title">游戏结束</h2>
            <p class="overlay-desc">本局得分：{{ score }}</p>
            <div class="overlay-actions">
              <button
                type="button"
                class="ctrl-btn ctrl-btn--primary"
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
          class="dpad-btn"
          aria-label="向上"
          @click="move('up')"
        >
          <ArrowUp :size="18" :stroke-width="2" aria-hidden="true" />
        </button>
        <div class="dpad-middle">
          <button
            type="button"
            class="dpad-btn"
            aria-label="向左"
            @click="move('left')"
          >
            <ArrowLeft :size="18" :stroke-width="2" aria-hidden="true" />
          </button>
          <button
            type="button"
            class="dpad-btn"
            aria-label="向下"
            @click="move('down')"
          >
            <ArrowDown :size="18" :stroke-width="2" aria-hidden="true" />
          </button>
          <button
            type="button"
            class="dpad-btn"
            aria-label="向右"
            @click="move('right')"
          >
            <ArrowRight :size="18" :stroke-width="2" aria-hidden="true" />
          </button>
        </div>
      </div>

      <p class="hint-text">支持方向键 / WASD、触屏滑动、鼠标拖拽或点击方向键</p>
    </div>
  </div>
</template>

<style scoped>
.game-2048 {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  user-select: none;
}

.game-shell {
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
  font-size: 42px;
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.04em;
  color: var(--ink-primary);
}

.game-subtitle {
  margin: 5px 0 0;
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.14em;
  color: var(--accent);
}

.scores-row {
  display: flex;
  gap: 8px;
}

.score-card {
  min-width: 86px;
  padding: 8px 14px;
  border-radius: var(--radius-md);
  background-color: var(--bg-card);
  border: 1px solid var(--border);
  box-shadow: var(--shadow-xs);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.score-card--best {
  border-color: var(--border-strong);
  background-color: var(--bg-subtle);
}

.score-label {
  font-family: var(--font-mono);
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--ink-muted);
}

.score-value {
  font-family: var(--font-mono);
  font-size: 20px;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: var(--ink-primary);
}

.controls-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.controls-note {
  font-size: 13px;
  color: var(--ink-secondary);
}

.controls-actions {
  display: flex;
  gap: 8px;
}

.ctrl-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 8px 14px;
  border-radius: var(--radius-sm);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  border: 1px solid transparent;
  transition: background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out),
    opacity var(--dur-fast) var(--ease-out);
}

.ctrl-btn:disabled {
  opacity: 0.42;
  cursor: not-allowed;
}

.ctrl-btn--primary {
  background-color: var(--ink-primary);
  border-color: var(--ink-primary);
  color: #ffffff;
}

.ctrl-btn--primary:hover:not(:disabled) {
  background-color: var(--accent);
  border-color: var(--accent);
}

.ctrl-btn--secondary {
  background-color: var(--bg-card);
  border-color: var(--border-strong);
  color: var(--ink-primary);
}

.ctrl-btn--secondary:hover:not(:disabled) {
  border-color: var(--ink-primary);
}

.board-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 1;
  padding: 12px;
  border-radius: var(--radius-lg);
  background-color: #dcd6ca;
  border: 1px solid var(--border-strong);
  box-shadow: inset 0 2px 6px rgba(20, 20, 19, 0.06);
  touch-action: none;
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
  border-radius: var(--radius-md);
  background-color: #cfc8ba;
}

.tile {
  width: 100%;
  height: 100%;
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-mono);
  font-size: 28px;
  font-weight: 700;
  letter-spacing: -0.02em;
  box-shadow: 0 2px 5px rgba(20, 20, 19, 0.08);
}

.tile--new {
  animation: tile-pop-in 0.16s var(--ease-out);
}

.tile--merged {
  animation: tile-merge-pop 0.2s var(--ease-out);
}

@keyframes tile-pop-in {
  0% {
    transform: scale(0.5);
    opacity: 0.3;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes tile-merge-pop {
  0% {
    transform: scale(0.9);
  }
  50% {
    transform: scale(1.08);
  }
  100% {
    transform: scale(1);
  }
}

/* Tactile Ceramic / Braun Palette — High Contrast (>= 4.5:1) */
.tile-2 {
  background-color: #faf8f4;
  color: #1f1e1c;
  border: 1px solid #e6e1d6;
}

.tile-4 {
  background-color: #efe7d8;
  color: #1f1e1c;
  border: 1px solid #dfd3be;
}

.tile-8 {
  background-color: #e6b88a;
  color: #1f1a14;
}

.tile-16 {
  background-color: #dc8656;
  color: #ffffff;
}

.tile-32 {
  background-color: #c84b31;
  color: #ffffff;
}

.tile-64 {
  background-color: #9f3320;
  color: #ffffff;
}

.tile-128 {
  background-color: #c9942c;
  color: #ffffff;
  font-size: 24px;
}

.tile-256 {
  background-color: #a6741b;
  color: #ffffff;
  font-size: 24px;
}

.tile-512 {
  background-color: #4b6b52;
  color: #ffffff;
  font-size: 24px;
}

.tile-1024 {
  background-color: #1f4437;
  color: #ffffff;
  font-size: 20px;
}

.tile-2048 {
  background-color: #141413;
  color: #f3cf7a;
  font-size: 20px;
}

.tile-super {
  background-color: #141413;
  color: #ffffff;
  font-size: 18px;
}

.board-overlay {
  position: absolute;
  inset: 0;
  border-radius: var(--radius-lg);
  background-color: rgba(245, 243, 238, 0.88);
  backdrop-filter: blur(4px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  z-index: 10;
}

.overlay-card {
  width: 100%;
  max-width: 300px;
  padding: 24px 20px;
  border-radius: var(--radius-lg);
  background-color: var(--bg-card);
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow-md);
  text-align: center;
}

.overlay-kicker {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--accent);
  margin-bottom: 6px;
}

.overlay-title {
  margin: 0 0 8px;
  font-size: 24px;
  font-weight: 700;
  color: var(--ink-primary);
}

.overlay-desc {
  margin: 0 0 18px;
  font-size: 14px;
  color: var(--ink-secondary);
}

.overlay-actions {
  display: flex;
  justify-content: center;
  gap: 8px;
  flex-wrap: wrap;
}

.dpad {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  margin-top: 2px;
}

.dpad-middle {
  display: flex;
  gap: 6px;
}

.dpad-btn {
  width: 48px;
  height: 44px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-strong);
  background-color: var(--bg-card);
  color: var(--ink-primary);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: var(--shadow-xs);
  transition: background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out);
}

.dpad-btn:hover {
  border-color: var(--ink-primary);
  background-color: var(--bg-subtle);
}

.hint-text {
  text-align: center;
  font-size: 12px;
  color: var(--ink-muted);
}

@media (max-width: 480px) {
  .tile {
    font-size: 22px;
  }

  .tile-128,
  .tile-256,
  .tile-512 {
    font-size: 19px;
  }

  .tile-1024,
  .tile-2048,
  .tile-super {
    font-size: 16px;
  }
}
</style>
