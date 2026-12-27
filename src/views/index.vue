<script setup lang="ts">
import { computed, onMounted, onUnmounted, reactive, ref, type Component } from 'vue'
import {
  ArrowUpRight,
  Compass,
  Gamepad2,
  Globe,
  Search,
  X
} from 'lucide-vue-next'

const emit = defineEmits<{
  openGames: []
}>()

interface NavItem {
  id: string
  title: string
  description: string
  url: string
  domain: string
  tag: string
  accent: string
  glow: string
  icon: Component
  internal?: boolean
}

interface SearchEngine {
  id: 'local' | 'google' | 'bing' | 'github'
  label: string
  placeholder: string
  searchUrl?: (query: string) => string
}

// 后续新增导航站点，直接在此数组中添加对象即可
const navItems: NavItem[] = [
  {
    id: 'kian-ddns',
    title: 'Kian DDNS',
    description: '个人动态域名解析与数字空间入口',
    url: 'https://kian.ddns.ge/',
    domain: 'kian.ddns.ge',
    tag: 'SITE',
    accent: '#818cf8',
    glow: 'rgba(129, 140, 248, 0.32)',
    icon: Globe
  },
  {
    id: 'games-hub',
    title: '游戏空间',
    description: '圣诞树特效舞台、霓虹 2048 与圣诞记忆翻牌',
    url: '#games',
    domain: 'internal://games',
    tag: 'GAMES',
    accent: '#f472b6',
    glow: 'rgba(244, 114, 182, 0.32)',
    icon: Gamepad2,
    internal: true
  }
]

const searchEngines: SearchEngine[] = [
  {
    id: 'local',
    label: '站内直达',
    placeholder: '筛选导航卡片，按 Enter 快速直达...'
  },
  {
    id: 'google',
    label: 'Google',
    placeholder: '使用 Google 搜索全网内容...',
    searchUrl: (q) => `https://www.google.com/search?q=${encodeURIComponent(q)}`
  },
  {
    id: 'bing',
    label: 'Bing',
    placeholder: '使用 Bing 搜索全网内容...',
    searchUrl: (q) => `https://www.bing.com/search?q=${encodeURIComponent(q)}`
  },
  {
    id: 'github',
    label: 'GitHub',
    placeholder: '在 GitHub 搜索开源仓库与代码...',
    searchUrl: (q) => `https://github.com/search?q=${encodeURIComponent(q)}`
  }
]

const activeEngineId = ref<SearchEngine['id']>('local')
const searchQuery = ref('')
const isSearchFocused = ref(false)
const searchInputRef = ref<HTMLInputElement | null>(null)

const activeEngine = computed(
  () => searchEngines.find((e) => e.id === activeEngineId.value) ?? searchEngines[0]
)

const filteredItems = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q || activeEngineId.value !== 'local') {
    return navItems
  }
  return navItems.filter(
    (item) =>
      item.title.toLowerCase().includes(q) ||
      item.description.toLowerCase().includes(q) ||
      item.tag.toLowerCase().includes(q) ||
      item.domain.toLowerCase().includes(q)
  )
})

const handleSearchSubmit = () => {
  const q = searchQuery.value.trim()
  if (!q) return

  if (activeEngineId.value === 'local') {
    const first = filteredItems.value[0]
    if (first) {
      if (first.internal) {
        emit('openGames')
      } else {
        window.open(first.url, '_blank', 'noopener,noreferrer')
      }
    }
    return
  }

  const urlBuilder = activeEngine.value.searchUrl
  if (urlBuilder) {
    window.open(urlBuilder(q), '_blank', 'noopener,noreferrer')
  }
}

const searchOnGoogleFallback = () => {
  const q = searchQuery.value.trim()
  if (!q) return
  window.open(`https://www.google.com/search?q=${encodeURIComponent(q)}`, '_blank', 'noopener,noreferrer')
}

// 实时时钟与问候语
const now = ref(new Date())
let clockTimer: number | undefined

const formattedTime = computed(() =>
  now.value.toLocaleTimeString('zh-CN', {
    hour12: false,
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
)

const formattedDate = computed(() =>
  now.value.toLocaleDateString('zh-CN', {
    month: 'long',
    day: 'numeric',
    weekday: 'short'
  })
)

const greeting = computed(() => {
  const h = now.value.getHours()
  if (h < 6) return '夜深了，注意休息'
  if (h < 12) return '早上好，开启高效一天'
  if (h < 18) return '下午好，保持灵感在线'
  return '晚上好，探索数字星海'
})

// 卡片 3D 倾斜与光斑追踪状态
interface CardTiltState {
  mx: number
  my: number
  rx: number
  ry: number
  active: boolean
}

const cardStates = reactive<Record<string, CardTiltState>>({})

const ensureCardState = (id: string): CardTiltState => {
  if (!cardStates[id]) {
    cardStates[id] = { mx: 50, my: 50, rx: 0, ry: 0, active: false }
  }
  return cardStates[id]
}

const handleCardMove = (id: string, event: MouseEvent) => {
  const el = event.currentTarget as HTMLElement | null
  if (!el) return
  const rect = el.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top
  const px = (x / rect.width) * 100
  const py = (y / rect.height) * 100

  const state = ensureCardState(id)
  state.mx = px
  state.my = py
  state.rx = ((y / rect.height) - 0.5) * -10
  state.ry = ((x / rect.width) - 0.5) * 10
  state.active = true
}

const handleCardLeave = (id: string) => {
  const state = ensureCardState(id)
  state.rx = 0
  state.ry = 0
  state.active = false
}

const getCardStyle = (item: NavItem) => {
  const state = ensureCardState(item.id)
  return {
    '--card-accent': item.accent,
    '--card-glow': item.glow,
    '--mx': `${state.mx}%`,
    '--my': `${state.my}%`,
    transform: state.active
      ? `perspective(1000px) rotateX(${state.rx.toFixed(2)}deg) rotateY(${state.ry.toFixed(2)}deg) translateY(-6px)`
      : 'perspective(1000px) rotateX(0deg) rotateY(0deg) translateY(0px)'
  }
}

// 快捷键：/ 或 Ctrl+K 聚焦搜索框，Esc 清空或失焦
const handleGlobalKeydown = (e: KeyboardEvent) => {
  const target = e.target as HTMLElement | null
  const isTyping =
    target && (target.tagName === 'INPUT' || target.tagName === 'TEXTAREA' || target.isContentEditable)

  if ((e.key === '/' && !isTyping) || ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k')) {
    e.preventDefault()
    searchInputRef.value?.focus()
  } else if (e.key === 'Escape' && isSearchFocused.value) {
    if (searchQuery.value) {
      searchQuery.value = ''
    } else {
      searchInputRef.value?.blur()
    }
  }
}

// 互动星空粒子连线 Canvas
const canvasRef = ref<HTMLCanvasElement | null>(null)
let animationFrameId = 0

interface Particle {
  x: number
  y: number
  vx: number
  vy: number
  radius: number
  color: string
  alpha: number
}

const initStarfield = () => {
  const canvas = canvasRef.value
  if (!canvas) return () => {}
  const ctx = canvas.getContext('2d')
  if (!ctx) return () => {}

  let width = window.innerWidth
  let height = window.innerHeight
  const dpr = Math.min(window.devicePixelRatio || 1, 2)

  const colors = ['#38bdf8', '#818cf8', '#e879f9', '#34d399']
  const mouse = { x: -9999, y: -9999 }
  let particles: Particle[] = []

  const resize = () => {
    width = window.innerWidth
    height = window.innerHeight
    canvas.width = Math.floor(width * dpr)
    canvas.height = Math.floor(height * dpr)
    canvas.style.width = `${width}px`
    canvas.style.height = `${height}px`
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

    const count = Math.min(Math.max(Math.floor((width * height) / 18000), 36), 88)
    particles = Array.from({ length: count }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      vx: (Math.random() - 0.5) * 0.35,
      vy: (Math.random() - 0.5) * 0.35,
      radius: Math.random() * 1.6 + 0.6,
      color: colors[Math.floor(Math.random() * colors.length)],
      alpha: Math.random() * 0.55 + 0.25
    }))
  }

  const onMouseMove = (e: MouseEvent) => {
    mouse.x = e.clientX
    mouse.y = e.clientY
  }

  const onMouseLeave = () => {
    mouse.x = -9999
    mouse.y = -9999
  }

  const render = () => {
    ctx.clearRect(0, 0, width, height)

    for (let i = 0; i < particles.length; i++) {
      const p = particles[i]
      p.x += p.vx
      p.y += p.vy

      if (p.x < 0 || p.x > width) p.vx *= -1
      if (p.y < 0 || p.y > height) p.vy *= -1

      // 绘制粒子
      ctx.beginPath()
      ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2)
      ctx.fillStyle = p.color
      ctx.globalAlpha = p.alpha
      ctx.fill()

      // 粒子间微弱连线
      for (let j = i + 1; j < particles.length; j++) {
        const q = particles[j]
        const dx = p.x - q.x
        const dy = p.y - q.y
        const dist = Math.hypot(dx, dy)
        if (dist < 120) {
          ctx.beginPath()
          ctx.moveTo(p.x, p.y)
          ctx.lineTo(q.x, q.y)
          ctx.strokeStyle = 'rgba(129, 140, 248, 0.14)'
          ctx.globalAlpha = (1 - dist / 120) * 0.7
          ctx.lineWidth = 0.8
          ctx.stroke()
        }
      }

      // 鼠标附近光束连线
      const mdx = p.x - mouse.x
      const mdy = p.y - mouse.y
      const mdist = Math.hypot(mdx, mdy)
      if (mdist < 160) {
        ctx.beginPath()
        ctx.moveTo(p.x, p.y)
        ctx.lineTo(mouse.x, mouse.y)
        ctx.strokeStyle = 'rgba(56, 189, 248, 0.35)'
        ctx.globalAlpha = (1 - mdist / 160) * 0.9
        ctx.lineWidth = 1
        ctx.stroke()
      }
    }

    ctx.globalAlpha = 1
    animationFrameId = window.requestAnimationFrame(render)
  }

  resize()
  render()

  window.addEventListener('resize', resize)
  window.addEventListener('mousemove', onMouseMove)
  window.addEventListener('mouseleave', onMouseLeave)

  return () => {
    window.cancelAnimationFrame(animationFrameId)
    window.removeEventListener('resize', resize)
    window.removeEventListener('mousemove', onMouseMove)
    window.removeEventListener('mouseleave', onMouseLeave)
  }
}

let cleanupStarfield: (() => void) | undefined

onMounted(() => {
  clockTimer = window.setInterval(() => {
    now.value = new Date()
  }, 1000)
  window.addEventListener('keydown', handleGlobalKeydown)
  cleanupStarfield = initStarfield()
})

onUnmounted(() => {
  if (clockTimer) window.clearInterval(clockTimer)
  window.removeEventListener('keydown', handleGlobalKeydown)
  cleanupStarfield?.()
})
</script>

<template>
  <div class="portal-page">
    <!-- 互动星空背景 -->
    <canvas ref="canvasRef" class="starfield-canvas" aria-hidden="true" />

    <!-- 动态极光光晕层 -->
    <div class="aurora-layer" aria-hidden="true">
      <div class="aurora-orb orb-1" />
      <div class="aurora-orb orb-2" />
      <div class="aurora-orb orb-3" />
    </div>

    <!-- 赛博透视网格底纹 -->
    <div class="cyber-grid" aria-hidden="true" />

    <!-- 主内容容器 -->
    <div class="portal-shell">
      <!-- 顶部 HUD 导航栏 -->
      <header class="top-hud">
        <div class="brand">
          <div class="brand-emblem">
            <Compass class="brand-icon" :size="18" />
          </div>
          <div class="brand-meta">
            <span class="brand-name">BUNORS</span>
            <span class="status-pill">
              <span class="status-dot" />
              PORTAL ONLINE
            </span>
          </div>
        </div>

        <div class="hud-actions">
          <button type="button" class="hud-games-btn" @click="emit('openGames')">
            <Gamepad2 :size="16" />
            <span>游戏空间</span>
          </button>
          <div class="clock-hud">
            <span class="clock-time">{{ formattedTime }}</span>
            <span class="clock-date">{{ formattedDate }}</span>
          </div>
        </div>
      </header>

      <!-- Hero 区域与全局搜索框 -->
      <main class="main-stage">
        <section class="hero">
          <div class="greeting-chip">
            <span class="chip-spark" />
            <span>{{ greeting }}</span>
          </div>

          <h1 class="hero-title">
            <span class="title-gradient">探索你的数字星海</span>
          </h1>
          <p class="hero-subtitle">
            极简 · 极速 · 沉浸式个人网站导航入口，一键直达核心站点
          </p>

          <!-- 悬浮玻璃搜索栏 -->
          <div class="search-wrapper">
            <div class="engine-tabs" role="tablist" aria-label="搜索引擎切换">
              <button
                v-for="engine in searchEngines"
                :key="engine.id"
                type="button"
                role="tab"
                class="engine-tab"
                :class="{ active: activeEngineId === engine.id }"
                :aria-selected="activeEngineId === engine.id"
                @click="activeEngineId = engine.id"
              >
                {{ engine.label }}
              </button>
            </div>

            <form
              class="search-box"
              :class="{ focused: isSearchFocused }"
              @submit.prevent="handleSearchSubmit"
            >
              <Search class="search-icon" :size="18" />
              <input
                ref="searchInputRef"
                v-model="searchQuery"
                type="text"
                class="search-input"
                :placeholder="activeEngine.placeholder"
                autocomplete="off"
                @focus="isSearchFocused = true"
                @blur="isSearchFocused = false"
              />
              <button
                v-if="searchQuery"
                type="button"
                class="clear-btn"
                aria-label="清空搜索"
                @click="searchQuery = ''"
              >
                <X :size="15" />
              </button>
              <kbd v-else class="shortcut-badge">/</kbd>
              <button type="submit" class="search-submit">
                直达
              </button>
            </form>
          </div>
        </section>

        <!-- 精选导航卡片区 -->
        <section class="nav-section" aria-label="精选站点导航">
          <div class="section-header">
            <div class="section-title-group">
              <span class="section-bar" />
              <h2 class="section-title">精选入口</h2>
            </div>
            <span class="section-count">{{ filteredItems.length }} / {{ navItems.length }} 站点</span>
          </div>

          <div v-if="filteredItems.length > 0" class="nav-grid">
            <a
              v-for="item in filteredItems"
              :key="item.id"
              :href="item.url"
              :target="item.internal ? undefined : '_blank'"
              :rel="item.internal ? undefined : 'noopener noreferrer'"
              class="nav-card"
              :style="getCardStyle(item)"
              @click="item.internal && ($event.preventDefault(), emit('openGames'))"
              @mousemove="handleCardMove(item.id, $event)"
              @mouseleave="handleCardLeave(item.id)"
            >
              <div class="card-spotlight" aria-hidden="true" />
              <div class="card-border-glow" aria-hidden="true" />

              <div class="card-inner">
                <div class="card-top">
                  <div class="card-icon-wrap">
                    <component :is="item.icon" :size="24" class="card-icon" />
                  </div>
                  <div class="card-top-right">
                    <span class="card-tag">{{ item.tag }}</span>
                    <span class="card-arrow">
                      <ArrowUpRight :size="18" />
                    </span>
                  </div>
                </div>

                <div class="card-body">
                  <h3 class="card-title">{{ item.title }}</h3>
                  <p class="card-desc">{{ item.description }}</p>
                </div>

                <div class="card-footer">
                  <span class="card-domain">{{ item.domain }}</span>
                  <span class="card-launch">点击访问</span>
                </div>
              </div>
            </a>
          </div>

          <!-- 无匹配时的快捷提示 -->
          <div v-else class="empty-state">
            <p class="empty-text">当前导航中未找到 “{{ searchQuery }}”</p>
            <div class="empty-actions">
              <button type="button" class="empty-btn primary" @click="searchOnGoogleFallback">
                在 Google 搜索
              </button>
              <button type="button" class="empty-btn" @click="searchQuery = ''">
                重置筛选
              </button>
            </div>
          </div>
        </section>
      </main>

      <!-- 底部极简信息栏 -->
      <footer class="portal-footer">
        <div class="footer-hints">
          <span><kbd>/</kbd> 快速搜索</span>
          <span class="divider">·</span>
          <span><kbd>Enter</kbd> 一键直达</span>
          <span class="divider">·</span>
          <span>更多站点持续扩展中</span>
        </div>
        <div class="footer-copy">© 2026 BUNORS</div>
      </footer>
    </div>
  </div>
</template>

<style scoped>
.portal-page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  overflow: hidden;
  background:
    radial-gradient(circle at 50% -10%, rgba(56, 189, 248, 0.14), transparent 55%),
    radial-gradient(circle at 85% 20%, rgba(168, 85, 247, 0.12), transparent 45%),
    #05070e;
}

.starfield-canvas {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
}

/* 极光流动光球 */
.aurora-layer {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  overflow: hidden;
}

.aurora-orb {
  position: absolute;
  border-radius: 999px;
  filter: blur(95px);
  opacity: 0.42;
  will-change: transform;
}

.orb-1 {
  width: 520px;
  height: 520px;
  top: -160px;
  left: -120px;
  background: radial-gradient(circle, rgba(56, 189, 248, 0.55), transparent 70%);
  animation: floatOrb1 16s ease-in-out infinite alternate;
}

.orb-2 {
  width: 480px;
  height: 480px;
  top: 12%;
  right: -140px;
  background: radial-gradient(circle, rgba(192, 132, 252, 0.5), transparent 70%);
  animation: floatOrb2 19s ease-in-out infinite alternate;
}

.orb-3 {
  width: 440px;
  height: 440px;
  bottom: -180px;
  left: 35%;
  background: radial-gradient(circle, rgba(52, 211, 153, 0.36), transparent 70%);
  animation: floatOrb3 22s ease-in-out infinite alternate;
}

@keyframes floatOrb1 {
  0% {
    transform: translate3d(0, 0, 0) scale(1);
  }
  100% {
    transform: translate3d(80px, 60px, 0) scale(1.12);
  }
}

@keyframes floatOrb2 {
  0% {
    transform: translate3d(0, 0, 0) scale(1);
  }
  100% {
    transform: translate3d(-70px, 90px, 0) scale(1.15);
  }
}

@keyframes floatOrb3 {
  0% {
    transform: translate3d(0, 0, 0) scale(1);
  }
  100% {
    transform: translate3d(60px, -70px, 0) scale(1.08);
  }
}

/* 细微赛博网格 */
.cyber-grid {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  background-image:
    linear-gradient(to right, rgba(148, 163, 184, 0.05) 1px, transparent 1px),
    linear-gradient(to bottom, rgba(148, 163, 184, 0.05) 1px, transparent 1px);
  background-size: 56px 56px;
  mask-image: radial-gradient(ellipse 80% 70% at 50% 35%, #000 35%, transparent 100%);
}

/* 主体容器 */
.portal-shell {
  position: relative;
  z-index: 1;
  min-height: 100vh;
  max-width: 1120px;
  margin: 0 auto;
  padding: 28px 24px 32px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

/* 顶部 HUD */
.top-hud {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 12px 18px;
  border-radius: 18px;
  background: rgba(10, 15, 29, 0.56);
  border: 1px solid rgba(148, 163, 184, 0.14);
  backdrop-filter: blur(18px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.25);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-emblem {
  width: 38px;
  height: 38px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, rgba(56, 189, 248, 0.22), rgba(192, 132, 252, 0.22));
  border: 1px solid rgba(125, 211, 252, 0.35);
  box-shadow: 0 0 20px rgba(56, 189, 248, 0.25);
}

.brand-icon {
  color: #7dd3fc;
  animation: spinSlow 14s linear infinite;
}

@keyframes spinSlow {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.brand-meta {
  display: flex;
  align-items: center;
  gap: 10px;
}

.brand-name {
  font-size: 16px;
  font-weight: 800;
  letter-spacing: 0.16em;
  background: linear-gradient(90deg, #f8fafc, #7dd3fc);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 3px 9px;
  border-radius: 999px;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: #6ee7b7;
  background: rgba(16, 185, 129, 0.12);
  border: 1px solid rgba(52, 211, 153, 0.28);
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #34d399;
  box-shadow: 0 0 10px #34d399;
  animation: pulseDot 2s ease-in-out infinite;
}

@keyframes pulseDot {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.45;
    transform: scale(0.8);
  }
}

.hud-actions {
  display: flex;
  align-items: center;
  gap: 14px;
}

.hud-games-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  border-radius: 999px;
  border: 1px solid rgba(244, 114, 182, 0.35);
  background: rgba(244, 114, 182, 0.12);
  color: #f9a8d4;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.hud-games-btn:hover {
  background: rgba(244, 114, 182, 0.22);
  border-color: rgba(244, 114, 182, 0.65);
  color: #fff;
  transform: translateY(-1px);
}

.clock-hud {
  display: flex;
  align-items: baseline;
  gap: 12px;
}

.clock-time {
  font-size: 18px;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  letter-spacing: 0.06em;
  color: #f1f5f9;
}

.clock-date {
  font-size: 12px;
  color: var(--text-secondary);
}

/* 中央舞台 */
.main-stage {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 48px 0 40px;
  gap: 48px;
}

/* Hero 区 */
.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.greeting-chip {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px;
  margin-bottom: 20px;
  border-radius: 999px;
  font-size: 13px;
  color: #cbd5e1;
  background: rgba(30, 41, 59, 0.55);
  border: 1px solid rgba(148, 163, 184, 0.2);
  backdrop-filter: blur(12px);
}

.chip-spark {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: linear-gradient(135deg, #38bdf8, #e879f9);
  box-shadow: 0 0 12px #38bdf8;
}

.hero-title {
  font-size: clamp(34px, 6vw, 58px);
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.12;
  margin-bottom: 14px;
}

.title-gradient {
  background: linear-gradient(110deg, #ffffff 10%, #7dd3fc 42%, #c084fc 72%, #34d399 100%);
  background-size: 220% auto;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: shimmerText 7s linear infinite;
}

@keyframes shimmerText {
  to {
    background-position: 220% center;
  }
}

.hero-subtitle {
  max-width: 540px;
  font-size: 15px;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: 32px;
}

/* 搜索框区域 */
.search-wrapper {
  width: 100%;
  max-width: 640px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.engine-tabs {
  display: inline-flex;
  padding: 4px;
  gap: 4px;
  border-radius: 999px;
  background: rgba(15, 23, 42, 0.65);
  border: 1px solid rgba(148, 163, 184, 0.14);
  backdrop-filter: blur(12px);
}

.engine-tab {
  border: none;
  background: transparent;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 500;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.22s ease;
}

.engine-tab:hover {
  color: #f8fafc;
}

.engine-tab.active {
  color: #05070e;
  font-weight: 600;
  background: linear-gradient(135deg, #7dd3fc, #c4b5fd);
  box-shadow: 0 4px 14px rgba(125, 211, 252, 0.35);
}

.search-box {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 8px 8px 18px;
  border-radius: 18px;
  background: rgba(11, 17, 32, 0.72);
  border: 1px solid rgba(148, 163, 184, 0.2);
  backdrop-filter: blur(22px);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.35);
  transition:
    border-color 0.25s ease,
    box-shadow 0.25s ease,
    transform 0.25s ease;
}

.search-box.focused {
  border-color: rgba(125, 211, 252, 0.65);
  box-shadow:
    0 0 0 4px rgba(56, 189, 248, 0.14),
    0 20px 50px rgba(0, 0, 0, 0.45);
  transform: translateY(-1px);
}

.search-icon {
  color: #7dd3fc;
  flex-shrink: 0;
}

.search-input {
  flex: 1;
  min-width: 0;
  border: none;
  outline: none;
  background: transparent;
  font-size: 15px;
  color: #f8fafc;
}

.search-input::placeholder {
  color: #64748b;
}

.clear-btn {
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: rgba(148, 163, 184, 0.14);
  color: #cbd5e1;
  cursor: pointer;
  transition: background 0.2s ease;
}

.clear-btn:hover {
  background: rgba(148, 163, 184, 0.28);
}

.shortcut-badge {
  padding: 3px 8px;
  border-radius: 7px;
  font-size: 12px;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  color: #94a3b8;
  background: rgba(30, 41, 59, 0.85);
  border: 1px solid rgba(148, 163, 184, 0.22);
}

.search-submit {
  border: none;
  padding: 10px 20px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 600;
  color: #05070e;
  background: linear-gradient(135deg, #38bdf8, #818cf8);
  cursor: pointer;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    filter 0.2s ease;
}

.search-submit:hover {
  filter: brightness(1.08);
  box-shadow: 0 6px 20px rgba(56, 189, 248, 0.35);
}

.search-submit:active {
  transform: scale(0.97);
}

/* 导航卡片区 */
.nav-section {
  width: 100%;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18px;
  padding: 0 4px;
}

.section-title-group {
  display: flex;
  align-items: center;
  gap: 10px;
}

.section-bar {
  width: 4px;
  height: 16px;
  border-radius: 999px;
  background: linear-gradient(180deg, #38bdf8, #c084fc);
  box-shadow: 0 0 12px rgba(56, 189, 248, 0.6);
}

.section-title {
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: #e2e8f0;
}

.section-count {
  font-size: 12px;
  color: var(--text-muted);
}

.nav-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
}

.nav-card {
  position: relative;
  display: block;
  border-radius: 22px;
  padding: 1px;
  background: rgba(148, 163, 184, 0.16);
  transition:
    transform 0.18s cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 0.28s ease;
  will-change: transform;
  overflow: hidden;
}

.nav-card:hover {
  box-shadow:
    0 24px 50px rgba(0, 0, 0, 0.45),
    0 0 36px var(--card-glow);
}

.card-border-glow {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  opacity: 0;
  background: radial-gradient(
    320px circle at var(--mx) var(--my),
    var(--card-accent),
    transparent 65%
  );
  transition: opacity 0.28s ease;
  pointer-events: none;
}

.nav-card:hover .card-border-glow {
  opacity: 0.9;
}

.card-inner {
  position: relative;
  z-index: 1;
  height: 100%;
  min-height: 210px;
  padding: 24px;
  border-radius: 21px;
  background: linear-gradient(160deg, rgba(15, 23, 42, 0.88), rgba(7, 11, 22, 0.94));
  backdrop-filter: blur(20px);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow: hidden;
}

.card-spotlight {
  position: absolute;
  inset: 0;
  z-index: 2;
  opacity: 0;
  pointer-events: none;
  background: radial-gradient(
    280px circle at var(--mx) var(--my),
    var(--card-glow),
    transparent 70%
  );
  transition: opacity 0.28s ease;
}

.nav-card:hover .card-spotlight {
  opacity: 0.45;
}

.card-top {
  position: relative;
  z-index: 3;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 22px;
}

.card-icon-wrap {
  width: 52px;
  height: 52px;
  border-radius: 16px;
  display: grid;
  place-items: center;
  background: rgba(15, 23, 42, 0.85);
  border: 1px solid rgba(148, 163, 184, 0.22);
  color: var(--card-accent);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
  transition:
    transform 0.28s ease,
    border-color 0.28s ease,
    box-shadow 0.28s ease;
}

.nav-card:hover .card-icon-wrap {
  transform: scale(1.06) translateY(-2px);
  border-color: var(--card-accent);
  box-shadow: 0 0 24px var(--card-glow);
}

.card-top-right {
  display: flex;
  align-items: center;
  gap: 8px;
}

.card-tag {
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: var(--card-accent);
  background: rgba(15, 23, 42, 0.75);
  border: 1px solid rgba(148, 163, 184, 0.2);
}

.card-arrow {
  width: 30px;
  height: 30px;
  border-radius: 10px;
  display: grid;
  place-items: center;
  color: #94a3b8;
  background: rgba(30, 41, 59, 0.5);
  transition:
    transform 0.25s ease,
    color 0.25s ease,
    background 0.25s ease;
}

.nav-card:hover .card-arrow {
  color: #f8fafc;
  background: rgba(255, 255, 255, 0.12);
  transform: translate(2px, -2px);
}

.card-body {
  position: relative;
  z-index: 3;
  margin-bottom: 20px;
}

.card-title {
  font-size: 20px;
  font-weight: 700;
  color: #f8fafc;
  margin-bottom: 8px;
  letter-spacing: -0.01em;
}

.card-desc {
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--text-secondary);
}

.card-footer {
  position: relative;
  z-index: 3;
  padding-top: 14px;
  border-top: 1px solid rgba(148, 163, 184, 0.12);
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 12px;
}

.card-domain {
  color: var(--text-muted);
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}

.card-launch {
  color: var(--card-accent);
  font-weight: 600;
  opacity: 0.78;
  transition: opacity 0.25s ease;
}

.nav-card:hover .card-launch {
  opacity: 1;
}

/* 空状态 */
.empty-state {
  padding: 44px 24px;
  border-radius: 20px;
  text-align: center;
  background: rgba(15, 23, 42, 0.55);
  border: 1px dashed rgba(148, 163, 184, 0.24);
  backdrop-filter: blur(14px);
}

.empty-text {
  font-size: 15px;
  color: #cbd5e1;
  margin-bottom: 18px;
}

.empty-actions {
  display: flex;
  justify-content: center;
  gap: 12px;
}

.empty-btn {
  padding: 9px 18px;
  border-radius: 10px;
  border: 1px solid rgba(148, 163, 184, 0.26);
  background: rgba(30, 41, 59, 0.7);
  color: #e2e8f0;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.empty-btn:hover {
  border-color: rgba(148, 163, 184, 0.5);
}

.empty-btn.primary {
  border-color: transparent;
  color: #05070e;
  font-weight: 600;
  background: linear-gradient(135deg, #38bdf8, #818cf8);
}

/* 页脚 */
.portal-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-top: 18px;
  border-top: 1px solid rgba(148, 163, 184, 0.1);
  font-size: 12px;
  color: var(--text-muted);
}

.footer-hints {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.footer-hints kbd {
  padding: 2px 6px;
  border-radius: 5px;
  font-size: 11px;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  color: #cbd5e1;
  background: rgba(30, 41, 59, 0.8);
  border: 1px solid rgba(148, 163, 184, 0.2);
}

.divider {
  opacity: 0.4;
}

.footer-copy {
  letter-spacing: 0.08em;
}

/* 响应式 */
@media (max-width: 900px) {
  .nav-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .portal-shell {
    padding: 18px 16px 24px;
  }

  .top-hud {
    flex-direction: column;
    align-items: flex-start;
  }

  .status-pill {
    display: none;
  }

  .hud-actions {
  display: flex;
  align-items: center;
  gap: 14px;
}

.hud-games-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  border-radius: 999px;
  border: 1px solid rgba(244, 114, 182, 0.35);
  background: rgba(244, 114, 182, 0.12);
  color: #f9a8d4;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.hud-games-btn:hover {
  background: rgba(244, 114, 182, 0.22);
  border-color: rgba(244, 114, 182, 0.65);
  color: #fff;
  transform: translateY(-1px);
}

.clock-hud {
    width: 100%;
    justify-content: space-between;
  }

  .main-stage {
    padding: 32px 0;
    gap: 36px;
  }

  .nav-grid {
    grid-template-columns: 1fr;
  }

  .search-submit {
    padding: 10px 14px;
  }

  .portal-footer {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
