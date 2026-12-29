<script setup lang="ts">
import {
  ArrowLeft,
  ArrowUpRight,
  Gamepad2,
  Grid2X2,
  Sparkles,
  TreePine
} from 'lucide-vue-next'
import ChristmasTree from './ChristmasTree.vue'
import Game2048 from './Game2048.vue'
import MemoryMatch from './MemoryMatch.vue'

export type GameTab = 'lobby' | 'christmas-tree' | '2048' | 'memory-match'

const props = withDefaults(
  defineProps<{
    activeTab?: GameTab
  }>(),
  {
    activeTab: 'lobby'
  }
)

const emit = defineEmits<{
  back: []
  selectTab: [tab: GameTab]
}>()

const games = [
  {
    id: 'christmas-tree' as const,
    index: '01',
    title: '冬夜圣诞树舞台',
    description: '3D 粒子圣诞树、交互雪花风场、许愿天灯与八音盒旋律。',
    tag: 'STAGE',
    tone: 'pine',
    icon: TreePine
  },
  {
    id: '2048' as const,
    index: '02',
    title: '桌面版 2048',
    description: '经典 4×4 数字合成，支持一步撤销、键盘与触屏滑动操作。',
    tag: 'PUZZLE',
    tone: 'accent',
    icon: Grid2X2
  },
  {
    id: 'memory-match' as const,
    index: '03',
    title: '节日记忆翻牌',
    description: '三档棋盘难度与连击计分，在限定步数内完成冬日配对。',
    tag: 'MEMORY',
    tone: 'ink',
    icon: Sparkles
  }
]
</script>

<template>
  <div class="game-hub">
    <header class="hub-header">
      <div class="hub-header-inner">
        <button type="button" class="back-btn" @click="emit('back')">
          <ArrowLeft :size="15" :stroke-width="1.8" aria-hidden="true" />
          <span>返回索引</span>
        </button>

        <nav class="hub-tabs" aria-label="互动项目切换">
          <button
            type="button"
            class="tab-btn"
            :class="{ active: props.activeTab === 'lobby' }"
            @click="emit('selectTab', 'lobby')"
          >
            <Gamepad2 :size="15" :stroke-width="1.8" aria-hidden="true" />
            <span>工坊大厅</span>
          </button>
          <button
            v-for="game in games"
            :key="game.id"
            type="button"
            class="tab-btn"
            :class="{ active: props.activeTab === game.id }"
            @click="emit('selectTab', game.id)"
          >
            <component :is="game.icon" :size="15" :stroke-width="1.8" aria-hidden="true" />
            <span>{{ game.title }}</span>
          </button>
        </nav>
      </div>
    </header>

    <main class="hub-stage" :class="{ 'hub-stage--flush': props.activeTab === 'christmas-tree' }">
      <section v-if="props.activeTab === 'lobby'" class="lobby-section">
        <div class="lobby-header">
          <p class="lobby-eyebrow">BUNORS · INTERACTIVE STUDIO</p>
          <h1 class="lobby-title">
            互动游戏工坊
            <span class="lobby-title-serif">Playground</span>
          </h1>
          <p class="lobby-subtitle">挑选一个轻交互舞台或益智小游戏，随时开启片刻放松。</p>
        </div>

        <div class="lobby-grid">
          <button
            v-for="game in games"
            :key="game.id"
            type="button"
            class="lobby-card"
            :class="`lobby-card--${game.tone}`"
            @click="emit('selectTab', game.id)"
          >
            <div class="lobby-card-top">
              <div class="lobby-icon-frame">
                <component :is="game.icon" :size="20" :stroke-width="1.75" aria-hidden="true" />
              </div>
              <div class="lobby-badges">
                <span class="lobby-num">{{ game.index }}</span>
                <span class="lobby-tag">{{ game.tag }}</span>
              </div>
            </div>

            <div class="lobby-card-body">
              <h2 class="lobby-card-title">{{ game.title }}</h2>
              <p class="lobby-card-desc">{{ game.description }}</p>
            </div>

            <div class="lobby-card-footer">
              <span class="lobby-card-cta">
                <span>开始体验</span>
                <ArrowUpRight class="lobby-arrow" :size="15" :stroke-width="1.8" aria-hidden="true" />
              </span>
            </div>
          </button>
        </div>
      </section>

      <ChristmasTree v-else-if="props.activeTab === 'christmas-tree'" />
      <Game2048 v-else-if="props.activeTab === '2048'" />
      <MemoryMatch v-else-if="props.activeTab === 'memory-match'" />
    </main>
  </div>
</template>

<style scoped>
.game-hub {
  min-height: 100vh;
  background-color: var(--bg-paper);
  color: var(--ink-primary);
  display: flex;
  flex-direction: column;
}

.hub-header {
  position: sticky;
  top: 0;
  z-index: 30;
  background-color: rgba(245, 243, 238, 0.92);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border);
}

.hub-header-inner {
  max-width: 1120px;
  margin: 0 auto;
  padding: 12px 24px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.back-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 13px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-strong);
  background-color: var(--bg-card);
  color: var(--ink-primary);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: border-color var(--dur-fast) var(--ease-out),
    background-color var(--dur-fast) var(--ease-out);
}

.back-btn:hover {
  border-color: var(--ink-primary);
  background-color: var(--bg-hover);
}

.hub-tabs {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 4px;
  padding: 4px;
  border-radius: var(--radius-md);
  background-color: var(--bg-subtle);
  border: 1px solid var(--border);
}

.tab-btn {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border-radius: var(--radius-sm);
  border: none;
  background: transparent;
  color: var(--ink-secondary);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out),
    color var(--dur-fast) var(--ease-out),
    box-shadow var(--dur-fast) var(--ease-out);
}

.tab-btn:hover {
  color: var(--ink-primary);
}

.tab-btn.active {
  background-color: var(--bg-card);
  color: var(--ink-primary);
  font-weight: 600;
  box-shadow: var(--shadow-xs);
}

.hub-stage {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 36px 24px 56px;
}

.hub-stage--flush {
  padding: 0;
}

.lobby-section {
  max-width: 1040px;
  width: 100%;
  margin: 12px auto 0;
}

.lobby-header {
  margin-bottom: 32px;
  padding-bottom: 24px;
  border-bottom: 1px solid var(--border);
}

.lobby-eyebrow {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--accent);
  margin-bottom: 10px;
}

.lobby-title {
  font-size: clamp(28px, 4.2vw, 40px);
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.15;
  color: var(--ink-primary);
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 12px;
}

.lobby-title-serif {
  font-family: var(--font-serif);
  font-style: italic;
  font-weight: 400;
  font-size: clamp(32px, 4.6vw, 44px);
  color: var(--ink-muted);
}

.lobby-subtitle {
  margin-top: 10px;
  color: var(--ink-secondary);
  font-size: 15px;
}

.lobby-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 18px;
}

.lobby-card {
  text-align: left;
  padding: 24px;
  border-radius: var(--radius-lg);
  border: 1px solid var(--border);
  background-color: var(--bg-card);
  box-shadow: var(--shadow-xs);
  color: var(--ink-primary);
  cursor: pointer;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 20px;
  transition: transform var(--dur-base) var(--ease-out),
    border-color var(--dur-base) var(--ease-out),
    box-shadow var(--dur-base) var(--ease-out);
}

.lobby-card:hover {
  transform: translateY(-2px);
  border-color: var(--ink-primary);
  box-shadow: var(--shadow-md);
}

.lobby-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.lobby-icon-frame {
  width: 42px;
  height: 42px;
  border-radius: var(--radius-md);
  display: grid;
  place-items: center;
  background-color: var(--bg-paper);
  border: 1px solid var(--border);
  color: var(--ink-primary);
  transition: background-color var(--dur-base) var(--ease-out),
    border-color var(--dur-base) var(--ease-out),
    color var(--dur-base) var(--ease-out);
}

.lobby-card--pine:hover .lobby-icon-frame {
  background-color: var(--pine);
  border-color: var(--pine);
  color: #ffffff;
}

.lobby-card--accent:hover .lobby-icon-frame {
  background-color: var(--accent);
  border-color: var(--accent);
  color: #ffffff;
}

.lobby-card--ink:hover .lobby-icon-frame {
  background-color: var(--ink-primary);
  border-color: var(--ink-primary);
  color: #ffffff;
}

.lobby-badges {
  display: flex;
  align-items: center;
  gap: 8px;
}

.lobby-num {
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-muted);
}

.lobby-tag {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.06em;
  padding: 3px 8px;
  border-radius: 4px;
  background-color: var(--bg-subtle);
  color: var(--ink-secondary);
}

.lobby-card-body {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.lobby-card-title {
  font-size: 19px;
  font-weight: 700;
  letter-spacing: -0.015em;
  color: var(--ink-primary);
}

.lobby-card-desc {
  font-size: 14px;
  line-height: 1.6;
  color: var(--ink-secondary);
}

.lobby-card-footer {
  padding-top: 14px;
  border-top: 1px solid var(--bg-subtle);
}

.lobby-card-cta {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 13px;
  font-weight: 600;
  color: var(--ink-primary);
}

.lobby-arrow {
  transition: transform var(--dur-fast) var(--ease-out);
}

.lobby-card:hover .lobby-arrow {
  transform: translate(2px, -2px);
}

@media (max-width: 680px) {
  .hub-header-inner {
    padding: 10px 16px;
  }

  .hub-stage {
    padding: 24px 16px 40px;
  }

  .hub-stage--flush {
    padding: 0;
  }
}
</style>
