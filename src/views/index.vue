<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, type Component } from 'vue'
import {
  ArrowUpRight,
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
  index: string
  title: string
  description: string
  url: string
  domain: string
  tag: string
  tone: 'accent' | 'pine'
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
    index: '01',
    title: 'Kian DDNS',
    description: '个人动态域名解析与数字空间入口，快速连接自托管服务',
    url: 'https://kian.ddns.ge/',
    domain: 'kian.ddns.ge',
    tag: 'SITE',
    tone: 'pine',
    icon: Globe
  },
  {
    id: 'games-hub',
    index: '02',
    title: '互动游戏工坊',
    description: '冬夜圣诞树 3D 舞台、桌面版 2048 与节日记忆翻牌',
    url: '#games',
    domain: 'bunors / games',
    tag: 'STUDIO',
    tone: 'accent',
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
  if (h < 18) return '下午好，保持专注与灵感'
  return '晚上好，欢迎回到工作台'
})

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

onMounted(() => {
  clockTimer = window.setInterval(() => {
    now.value = new Date()
  }, 1000)
  window.addEventListener('keydown', handleGlobalKeydown)
})

onUnmounted(() => {
  if (clockTimer) window.clearInterval(clockTimer)
  window.removeEventListener('keydown', handleGlobalKeydown)
})
</script>

<template>
  <div class="portal-page">
    <!-- 顶部建筑感页眉 -->
    <header class="masthead">
      <div class="masthead-inner">
        <div class="brand">
          <span class="brand-mark" aria-hidden="true">
            <span class="mark-bar" />
            <span class="mark-dots">
              <span class="mark-dot" />
              <span class="mark-dot mark-dot--accent" />
            </span>
          </span>
          <div class="brand-copy">
            <span class="brand-name">BUNORS</span>
            <span class="brand-edition">INDEX · 2026</span>
          </div>
        </div>

        <div class="masthead-right">
          <div class="clock-readout" aria-label="当前时间">
            <span class="clock-time">{{ formattedTime }}</span>
            <span class="clock-sep" aria-hidden="true">/</span>
            <span class="clock-date">{{ formattedDate }}</span>
          </div>
          <button type="button" class="studio-btn" @click="emit('openGames')">
            <Gamepad2 :size="15" :stroke-width="1.8" aria-hidden="true" />
            <span>游戏工坊</span>
          </button>
        </div>
      </div>
    </header>

    <!-- 主内容区 -->
    <main class="portal-main">
      <!-- 编排式 Hero 与全局命令搜索栏 -->
      <section class="hero-band">
        <div class="hero-copy">
          <p class="hero-eyebrow">{{ greeting }}</p>
          <h1 class="hero-title">
            个人数字索引
            <span class="hero-title-serif">Directory</span>
          </h1>
          <p class="hero-subtitle">
            克制、清晰、即时直达的常用站点与互动小游戏入口。
          </p>
        </div>

        <!-- 纸面命令搜索栏 -->
        <div class="search-panel">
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
            class="search-bar"
            :class="{ focused: isSearchFocused }"
            @submit.prevent="handleSearchSubmit"
          >
            <Search class="search-icon" :size="17" :stroke-width="1.8" aria-hidden="true" />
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
              <X :size="15" :stroke-width="1.8" aria-hidden="true" />
            </button>
            <kbd v-else class="shortcut-key">/</kbd>
            <button type="submit" class="search-submit">
              直达
            </button>
          </form>
        </div>
      </section>

      <!-- 瑞士编号索引网格 -->
      <section class="directory-section" aria-label="精选站点导航">
        <div class="section-bar">
          <div class="section-heading">
            <span class="section-index">01</span>
            <h2 class="section-title">精选入口</h2>
          </div>
          <span class="section-meta">{{ filteredItems.length }} / {{ navItems.length }} ENTRIES</span>
        </div>

        <div v-if="filteredItems.length > 0" class="directory-grid">
          <a
            v-for="item in filteredItems"
            :key="item.id"
            :href="item.url"
            :target="item.internal ? undefined : '_blank'"
            :rel="item.internal ? undefined : 'noopener noreferrer'"
            class="entry-card"
            :class="`entry-card--${item.tone}`"
            @click="item.internal && ($event.preventDefault(), emit('openGames'))"
          >
            <div class="entry-top">
              <div class="entry-icon-frame">
                <component :is="item.icon" :size="20" :stroke-width="1.75" aria-hidden="true" />
              </div>
              <div class="entry-badges">
                <span class="entry-num">{{ item.index }}</span>
                <span class="entry-tag">{{ item.tag }}</span>
              </div>
            </div>

            <div class="entry-body">
              <h3 class="entry-title">{{ item.title }}</h3>
              <p class="entry-desc">{{ item.description }}</p>
            </div>

            <div class="entry-footer">
              <span class="entry-domain">{{ item.domain }}</span>
              <span class="entry-cta">
                <span>进入</span>
                <ArrowUpRight class="entry-arrow" :size="15" :stroke-width="1.8" aria-hidden="true" />
              </span>
            </div>
          </a>
        </div>

        <!-- 无匹配时的快捷提示 -->
        <div v-else class="empty-state">
          <p class="empty-text">当前索引中未找到 “{{ searchQuery }}”</p>
          <div class="empty-actions">
            <button type="button" class="btn-solid" @click="searchOnGoogleFallback">
              在 Google 搜索
            </button>
            <button type="button" class="btn-ghost" @click="searchQuery = ''">
              重置筛选
            </button>
          </div>
        </div>
      </section>
    </main>

    <!-- 极简编排页脚 -->
    <footer class="portal-footer">
      <div class="footer-inner">
        <div class="footer-hints">
          <span><kbd>/</kbd> 聚焦搜索</span>
          <span class="footer-dot" aria-hidden="true">·</span>
          <span><kbd>Enter</kbd> 一键直达</span>
          <span class="footer-dot" aria-hidden="true">·</span>
          <span><kbd>Esc</kbd> 清空输入</span>
        </div>
        <div class="footer-copy">© 2026 BUNORS</div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.portal-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: var(--bg-paper);
  color: var(--ink-primary);
}

/* 顶部建筑感页眉 */
.masthead {
  position: sticky;
  top: 0;
  z-index: 20;
  background-color: rgba(245, 243, 238, 0.9);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border);
}

.masthead-inner {
  max-width: 1040px;
  margin: 0 auto;
  padding: 14px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-mark {
  width: 32px;
  height: 32px;
  border-radius: 7px;
  background-color: var(--ink-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3px;
  padding: 6px;
  flex-shrink: 0;
}

.mark-bar {
  width: 7px;
  height: 18px;
  border-radius: 1.5px;
  background-color: var(--bg-paper);
}

.mark-dots {
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.mark-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background-color: var(--bg-paper);
}

.mark-dot--accent {
  background-color: var(--accent);
}

.brand-copy {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.brand-name {
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.14em;
  color: var(--ink-primary);
}

.brand-edition {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.08em;
  color: var(--ink-muted);
}

.masthead-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.clock-readout {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--ink-secondary);
  font-variant-numeric: tabular-nums;
}

.clock-time {
  color: var(--ink-primary);
  font-weight: 600;
}

.clock-sep {
  color: var(--border-strong);
}

.studio-btn {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 14px;
  border-radius: var(--radius-sm);
  border: 1px solid var(--ink-primary);
  background-color: var(--ink-primary);
  color: #ffffff;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out);
}

.studio-btn:hover {
  background-color: var(--accent);
  border-color: var(--accent);
}

/* 主内容区 */
.portal-main {
  flex: 1;
  width: 100%;
  max-width: 1040px;
  margin: 0 auto;
  padding: 56px 24px 72px;
  display: flex;
  flex-direction: column;
  gap: 56px;
}

/* Hero + 命令搜索区 */
.hero-band {
  display: flex;
  flex-direction: column;
  gap: 28px;
}

.hero-copy {
  max-width: 680px;
}

.hero-eyebrow {
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: var(--accent);
  margin-bottom: 12px;
}

.hero-title {
  font-size: clamp(32px, 5vw, 48px);
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: -0.025em;
  color: var(--ink-primary);
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 14px;
}

.hero-title-serif {
  font-family: var(--font-serif);
  font-style: italic;
  font-weight: 400;
  font-size: clamp(36px, 5.4vw, 54px);
  color: var(--ink-muted);
  letter-spacing: 0;
}

.hero-subtitle {
  margin-top: 12px;
  font-size: 15px;
  color: var(--ink-secondary);
  line-height: 1.65;
}

/* 搜索面板 */
.search-panel {
  max-width: 720px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.engine-tabs {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 4px;
  align-self: flex-start;
  padding: 4px;
  border-radius: var(--radius-md);
  background-color: var(--bg-subtle);
  border: 1px solid var(--border);
}

.engine-tab {
  padding: 5px 12px;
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

.engine-tab:hover {
  color: var(--ink-primary);
}

.engine-tab.active {
  background-color: var(--bg-card);
  color: var(--ink-primary);
  font-weight: 600;
  box-shadow: var(--shadow-xs);
}

.search-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 7px 7px 7px 16px;
  border-radius: var(--radius-md);
  background-color: var(--bg-card);
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow-xs);
  transition: border-color var(--dur-fast) var(--ease-out),
    box-shadow var(--dur-fast) var(--ease-out);
}

.search-bar.focused {
  border-color: var(--ink-primary);
  box-shadow: 0 0 0 3px rgba(20, 20, 19, 0.08);
}

.search-icon {
  color: var(--ink-muted);
  flex-shrink: 0;
}

.search-input {
  flex: 1;
  min-width: 0;
  border: none;
  background: transparent;
  font-size: 15px;
  color: var(--ink-primary);
  outline: none;
  padding: 8px 0;
}

.search-input::placeholder {
  color: var(--ink-muted);
}

.clear-btn {
  width: 28px;
  height: 28px;
  border-radius: var(--radius-sm);
  border: none;
  background-color: var(--bg-subtle);
  color: var(--ink-secondary);
  display: grid;
  place-items: center;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out),
    color var(--dur-fast) var(--ease-out);
}

.clear-btn:hover {
  background-color: var(--border);
  color: var(--ink-primary);
}

.shortcut-key {
  padding: 2px 8px;
  border-radius: 5px;
  border: 1px solid var(--border);
  background-color: var(--bg-paper);
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--ink-muted);
}

.search-submit {
  padding: 9px 18px;
  border-radius: var(--radius-sm);
  border: none;
  background-color: var(--ink-primary);
  color: #ffffff;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out);
}

.search-submit:hover {
  background-color: var(--accent);
}

/* 瑞士编号索引网格 */
.directory-section {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.section-bar {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--border);
}

.section-heading {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.section-index {
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 600;
  color: var(--accent);
}

.section-title {
  font-size: 15px;
  font-weight: 600;
  color: var(--ink-primary);
  letter-spacing: 0.02em;
}

.section-meta {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.08em;
  color: var(--ink-muted);
}

.directory-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 18px;
}

.entry-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 20px;
  padding: 24px;
  border-radius: var(--radius-lg);
  background-color: var(--bg-card);
  border: 1px solid var(--border);
  box-shadow: var(--shadow-xs);
  cursor: pointer;
  transition: border-color var(--dur-base) var(--ease-out),
    box-shadow var(--dur-base) var(--ease-out),
    transform var(--dur-base) var(--ease-out);
}

.entry-card:hover {
  border-color: var(--ink-primary);
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.entry-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.entry-icon-frame {
  width: 42px;
  height: 42px;
  border-radius: var(--radius-md);
  display: grid;
  place-items: center;
  border: 1px solid var(--border);
  background-color: var(--bg-paper);
  color: var(--ink-primary);
  transition: background-color var(--dur-base) var(--ease-out),
    color var(--dur-base) var(--ease-out),
    border-color var(--dur-base) var(--ease-out);
}

.entry-card--accent:hover .entry-icon-frame {
  background-color: var(--accent);
  border-color: var(--accent);
  color: #ffffff;
}

.entry-card--pine:hover .entry-icon-frame {
  background-color: var(--pine);
  border-color: var(--pine);
  color: #ffffff;
}

.entry-badges {
  display: flex;
  align-items: center;
  gap: 8px;
}

.entry-num {
  font-family: var(--font-mono);
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-muted);
}

.entry-tag {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.06em;
  padding: 3px 8px;
  border-radius: 4px;
  background-color: var(--bg-subtle);
  color: var(--ink-secondary);
}

.entry-body {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.entry-title {
  font-size: 19px;
  font-weight: 700;
  letter-spacing: -0.015em;
  color: var(--ink-primary);
}

.entry-desc {
  font-size: 14px;
  line-height: 1.6;
  color: var(--ink-secondary);
}

.entry-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 14px;
  border-top: 1px solid var(--bg-subtle);
}

.entry-domain {
  font-family: var(--font-mono);
  font-size: 12px;
  color: var(--ink-muted);
}

.entry-cta {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  font-size: 13px;
  font-weight: 600;
  color: var(--ink-primary);
}

.entry-arrow {
  transition: transform var(--dur-fast) var(--ease-out);
}

.entry-card:hover .entry-arrow {
  transform: translate(2px, -2px);
}

/* 空状态 */
.empty-state {
  padding: 44px 24px;
  border-radius: var(--radius-lg);
  border: 1px dashed var(--border-strong);
  background-color: var(--bg-card);
  text-align: center;
}

.empty-text {
  font-size: 15px;
  color: var(--ink-secondary);
  margin-bottom: 18px;
}

.empty-actions {
  display: flex;
  justify-content: center;
  gap: 10px;
  flex-wrap: wrap;
}

.btn-solid,
.btn-ghost {
  padding: 9px 16px;
  border-radius: var(--radius-sm);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out);
}

.btn-solid {
  border: 1px solid var(--ink-primary);
  background-color: var(--ink-primary);
  color: #ffffff;
}

.btn-solid:hover {
  background-color: var(--accent);
  border-color: var(--accent);
}

.btn-ghost {
  border: 1px solid var(--border-strong);
  background-color: var(--bg-card);
  color: var(--ink-primary);
}

.btn-ghost:hover {
  border-color: var(--ink-primary);
}

/* 页脚 */
.portal-footer {
  border-top: 1px solid var(--border);
  background-color: var(--bg-paper);
}

.footer-inner {
  max-width: 1040px;
  margin: 0 auto;
  padding: 18px 24px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  font-size: 12px;
  color: var(--ink-muted);
}

.footer-hints {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
}

.footer-hints kbd {
  padding: 1px 6px;
  border-radius: 4px;
  border: 1px solid var(--border-strong);
  background-color: var(--bg-card);
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--ink-primary);
}

.footer-dot {
  color: var(--border-strong);
}

.footer-copy {
  font-family: var(--font-mono);
  letter-spacing: 0.06em;
}

@media (max-width: 680px) {
  .masthead-inner {
    padding: 12px 16px;
  }

  .brand-edition,
  .clock-readout {
    display: none;
  }

  .portal-main {
    padding: 36px 16px 48px;
    gap: 36px;
  }

  .directory-grid {
    grid-template-columns: 1fr;
  }

  .footer-inner {
    padding: 16px;
  }
}
</style>
