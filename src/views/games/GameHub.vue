<script setup lang="ts">
import { ArrowLeft, Gamepad2, Grid2X2, Sparkles, TreePine } from 'lucide-vue-next'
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
    title: '圣诞树特效舞台',
    description: '沉浸式冬日极光圣诞树粒子与灯光特效舞台',
    tag: 'STAGE',
    accent: '#34d399',
    icon: TreePine
  },
  {
    id: '2048' as const,
    title: '霓虹 2048',
    description: '经典数字合成玩法，赛博霓虹视觉与流畅手势',
    tag: 'PUZZLE',
    accent: '#38bdf8',
    icon: Grid2X2
  },
  {
    id: 'memory-match' as const,
    title: '圣诞记忆翻牌',
    description: '限时记忆配对挑战，点亮冬日节日徽章',
    tag: 'MEMORY',
    accent: '#f472b6',
    icon: Sparkles
  }
]
</script>

<template>
  <div class="game-hub">
    <header class="hub-nav">
      <button type="button" class="nav-btn back-btn" @click="emit('back')">
        <ArrowLeft :size="16" />
        <span>返回首页</span>
      </button>

      <nav class="hub-tabs" aria-label="游戏切换">
        <button
          type="button"
          class="nav-btn"
          :class="{ active: props.activeTab === 'lobby' }"
          @click="emit('selectTab', 'lobby')"
        >
          <Gamepad2 :size="16" />
          <span>游戏大厅</span>
        </button>
        <button
          v-for="game in games"
          :key="game.id"
          type="button"
          class="nav-btn"
          :class="{ active: props.activeTab === game.id }"
          @click="emit('selectTab', game.id)"
        >
          <component :is="game.icon" :size="16" />
          <span>{{ game.title }}</span>
        </button>
      </nav>
    </header>

    <main class="hub-stage">
      <section v-if="props.activeTab === 'lobby'" class="lobby-section">
        <div class="lobby-header">
          <h1 class="lobby-title">BUNORS 游戏空间</h1>
          <p class="lobby-subtitle">选择一个互动舞台或小游戏开始体验</p>
        </div>

        <div class="lobby-grid">
          <button
            v-for="game in games"
            :key="game.id"
            type="button"
            class="lobby-card"
            :style="{ '--card-accent': game.accent }"
            @click="emit('selectTab', game.id)"
          >
            <div class="lobby-card-top">
              <div class="lobby-icon-wrap">
                <component :is="game.icon" :size="24" />
              </div>
              <span class="lobby-tag">{{ game.tag }}</span>
            </div>
            <h2 class="lobby-card-title">{{ game.title }}</h2>
            <p class="lobby-card-desc">{{ game.description }}</p>
            <span class="lobby-card-cta">立即进入 →</span>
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
  background: radial-gradient(circle at 20% 10%, rgba(56, 189, 248, 0.14), transparent 45%),
    radial-gradient(circle at 80% 20%, rgba(244, 114, 182, 0.14), transparent 45%),
    #070b14;
  color: #f8fafc;
  display: flex;
  flex-direction: column;
}

.hub-nav {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 16px 24px;
  border-bottom: 1px solid rgba(148, 163, 184, 0.14);
  background: rgba(7, 11, 20, 0.78);
  backdrop-filter: blur(14px);
  position: sticky;
  top: 0;
  z-index: 20;
}

.hub-tabs {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}

.nav-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  border-radius: 999px;
  border: 1px solid rgba(148, 163, 184, 0.22);
  background: rgba(15, 23, 42, 0.65);
  color: #cbd5e1;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.nav-btn:hover {
  border-color: rgba(56, 189, 248, 0.5);
  color: #fff;
}

.nav-btn.active {
  background: rgba(56, 189, 248, 0.18);
  border-color: rgba(56, 189, 248, 0.65);
  color: #e0f2fe;
}

.hub-stage {
  flex: 1;
  display: flex;
  flex-direction: column;
  padding: 24px;
}

.lobby-section {
  max-width: 1080px;
  width: 100%;
  margin: 24px auto;
}

.lobby-header {
  margin-bottom: 28px;
}

.lobby-title {
  font-size: 28px;
  font-weight: 700;
  margin: 0 0 8px;
  background: linear-gradient(120deg, #38bdf8, #818cf8, #f472b6);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.lobby-subtitle {
  margin: 0;
  color: #94a3b8;
  font-size: 14px;
}

.lobby-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
}

.lobby-card {
  text-align: left;
  padding: 24px;
  border-radius: 18px;
  border: 1px solid rgba(148, 163, 184, 0.18);
  background: rgba(15, 23, 42, 0.72);
  color: #f8fafc;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  gap: 12px;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.lobby-card:hover {
  transform: translateY(-3px);
  border-color: var(--card-accent, #38bdf8);
  box-shadow: 0 14px 32px rgba(2, 6, 23, 0.55);
}

.lobby-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.lobby-icon-wrap {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  background: rgba(255, 255, 255, 0.06);
  color: var(--card-accent, #38bdf8);
}

.lobby-tag {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.08em;
  padding: 4px 10px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.06);
  color: #cbd5e1;
}

.lobby-card-title {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.lobby-card-desc {
  margin: 0;
  font-size: 13px;
  line-height: 1.6;
  color: #94a3b8;
  flex: 1;
}

.lobby-card-cta {
  font-size: 13px;
  font-weight: 500;
  color: var(--card-accent, #38bdf8);
}
</style>
