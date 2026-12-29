<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import {
  ChevronDown,
  ChevronUp,
  Send,
  Sparkles,
  TreePine,
  Volume2,
  VolumeX,
  Wand2
} from 'lucide-vue-next'

type ThemeKey = 'classic' | 'aurora' | 'cyber' | 'gold'
type LightModeKey = 'spiral' | 'breath' | 'rainbow' | 'twinkle'
type SnowDensityKey = 'light' | 'medium' | 'heavy'

interface ThemeConfig {
  key: ThemeKey
  label: string
  bgTop: string
  bgMid: string
  bgBottom: string
  aurora1: string
  aurora2: string
  aurora3: string
  hillBack: string
  hillFront: string
  hillHighlight: string
  needles: string[]
  ribbonA: string
  ribbonB: string
  ornaments: string[]
  starCore: string
  starGlow: string
  fireworks: string[]
}

const THEMES: Record<ThemeKey, ThemeConfig> = {
  classic: {
    key: 'classic',
    label: '经典圣诞',
    bgTop: '#030712',
    bgMid: '#091529',
    bgBottom: '#11243f',
    aurora1: 'rgba(34, 197, 94, 0.18)',
    aurora2: 'rgba(239, 68, 68, 0.12)',
    aurora3: 'rgba(56, 189, 248, 0.12)',
    hillBack: '#0a1628',
    hillFront: '#0f1f36',
    hillHighlight: 'rgba(186, 230, 253, 0.35)',
    needles: ['#052e16', '#14532d', '#166534', '#15803d', '#22c55e', '#4ade80'],
    ribbonA: '#fbbf24',
    ribbonB: '#f87171',
    ornaments: ['#ef4444', '#f59e0b', '#fef08a', '#38bdf8', '#f43f5e'],
    starCore: '#fef9c3',
    starGlow: '#f59e0b',
    fireworks: ['#ef4444', '#fbbf24', '#22c55e', '#f472b6', '#fde047', '#38bdf8']
  },
  aurora: {
    key: 'aurora',
    label: '极光冰雪',
    bgTop: '#020814',
    bgMid: '#071c36',
    bgBottom: '#0d2c4a',
    aurora1: 'rgba(56, 189, 248, 0.24)',
    aurora2: 'rgba(167, 139, 250, 0.18)',
    aurora3: 'rgba(45, 212, 191, 0.16)',
    hillBack: '#09182c',
    hillFront: '#0e243f',
    hillHighlight: 'rgba(125, 211, 252, 0.42)',
    needles: ['#082f49', '#0c4a6e', '#0369a1', '#0284c7', '#38bdf8', '#bae6fd'],
    ribbonA: '#a5f3fc',
    ribbonB: '#c4b5fd',
    ornaments: ['#38bdf8', '#e0f2fe', '#a78bfa', '#5eead4', '#f0abfc'],
    starCore: '#e0f2fe',
    starGlow: '#38bdf8',
    fireworks: ['#38bdf8', '#a78bfa', '#5eead4', '#e0f2fe', '#818cf8']
  },
  cyber: {
    key: 'cyber',
    label: '赛博霓虹',
    bgTop: '#070112',
    bgMid: '#150529',
    bgBottom: '#23093c',
    aurora1: 'rgba(236, 72, 153, 0.22)',
    aurora2: 'rgba(34, 211, 238, 0.20)',
    aurora3: 'rgba(168, 85, 247, 0.18)',
    hillBack: '#100420',
    hillFront: '#190730',
    hillHighlight: 'rgba(244, 114, 182, 0.36)',
    needles: ['#3b0764', '#581c87', '#7e22ce', '#ec4899', '#22d3ee', '#a3e635'],
    ribbonA: '#22d3ee',
    ribbonB: '#f472b6',
    ornaments: ['#f43f5e', '#22d3ee', '#a3e635', '#e879f9', '#facc15'],
    starCore: '#f5d0fe',
    starGlow: '#ec4899',
    fireworks: ['#ec4899', '#22d3ee', '#a3e635', '#facc15', '#c084fc']
  },
  gold: {
    key: 'gold',
    label: '暖金星河',
    bgTop: '#0a0602',
    bgMid: '#1a1107',
    bgBottom: '#291b0b',
    aurora1: 'rgba(251, 191, 36, 0.20)',
    aurora2: 'rgba(249, 115, 22, 0.15)',
    aurora3: 'rgba(253, 224, 71, 0.12)',
    hillBack: '#140e06',
    hillFront: '#1f150a',
    hillHighlight: 'rgba(253, 224, 71, 0.35)',
    needles: ['#422006', '#713f12', '#854d0e', '#ca8a04', '#eab308', '#fef08a'],
    ribbonA: '#fef08a',
    ribbonB: '#fb923c',
    ornaments: ['#fef08a', '#fbbf24', '#fb923c', '#fde68a', '#ffffff'],
    starCore: '#ffffff',
    starGlow: '#fbbf24',
    fireworks: ['#fef08a', '#fbbf24', '#fb923c', '#fde68a', '#f59e0b']
  }
}

const LIGHT_MODES: { key: LightModeKey; label: string }[] = [
  { key: 'spiral', label: '螺旋流光' },
  { key: 'breath', label: '浪漫呼吸' },
  { key: 'rainbow', label: '彩虹波浪' },
  { key: 'twinkle', label: '星辰闪烁' }
]

const SNOW_DENSITY: Record<SnowDensityKey, { label: string; count: number }> = {
  light: { label: '微雪', count: 100 },
  medium: { label: '浪漫中雪', count: 220 },
  heavy: { label: '暴雪纷飞', count: 380 }
}

const BLESSINGS = [
  '圣诞快乐，愿你被温柔与星光包围',
  '愿新年万事胜意，所求皆如愿',
  '惊喜降临：愿好运与幸福常伴你左右',
  '冬日虽寒，愿你心怀暖阳，岁岁平安',
  '愿你的每个梦想都能在星光下闪闪发光'
]

const stageRef = ref<HTMLDivElement | null>(null)
const canvasRef = ref<HTMLCanvasElement | null>(null)

const currentTheme = ref<ThemeKey>('classic')
const lightMode = ref<LightModeKey>('spiral')
const snowDensity = ref<SnowDensityKey>('medium')
const hudCollapsed = ref(false)
const musicEnabled = ref(false)
const wishText = ref('')
const activeToast = ref<{ text: string; id: number } | null>(null)

const themeConfig = computed(() => THEMES[currentTheme.value])

// --- Offscreen Pre-rendered Sprites ---
let glowSprite: HTMLCanvasElement | null = null
let flareSprite: HTMLCanvasElement | null = null
let crystalSprite: HTMLCanvasElement | null = null

function createSprites() {
  // 1. Soft radial bokeh glow
  const g = document.createElement('canvas')
  g.width = 64
  g.height = 64
  const gCtx = g.getContext('2d')
  if (gCtx) {
    const grad = gCtx.createRadialGradient(32, 32, 0, 32, 32, 32)
    grad.addColorStop(0, 'rgba(255, 255, 255, 1)')
    grad.addColorStop(0.25, 'rgba(255, 255, 255, 0.6)')
    grad.addColorStop(0.6, 'rgba(255, 255, 255, 0.15)')
    grad.addColorStop(1, 'rgba(255, 255, 255, 0)')
    gCtx.fillStyle = grad
    gCtx.fillRect(0, 0, 64, 64)
  }
  glowSprite = g

  // 2. Sharp 4-point star flare
  const f = document.createElement('canvas')
  f.width = 64
  f.height = 64
  const fCtx = f.getContext('2d')
  if (fCtx) {
    fCtx.translate(32, 32)
    const grad = fCtx.createRadialGradient(0, 0, 0, 0, 0, 28)
    grad.addColorStop(0, 'rgba(255, 255, 255, 1)')
    grad.addColorStop(0.3, 'rgba(255, 255, 255, 0.4)')
    grad.addColorStop(1, 'rgba(255, 255, 255, 0)')
    fCtx.fillStyle = grad
    fCtx.fillRect(-32, -32, 64, 64)

    fCtx.fillStyle = 'rgba(255, 255, 255, 0.92)'
    for (let i = 0; i < 2; i++) {
      fCtx.save()
      fCtx.rotate((i * Math.PI) / 2)
      fCtx.beginPath()
      fCtx.moveTo(0, -30)
      fCtx.quadraticCurveTo(2.5, -2.5, 30, 0)
      fCtx.quadraticCurveTo(2.5, 2.5, 0, 30)
      fCtx.quadraticCurveTo(-2.5, 2.5, -30, 0)
      fCtx.quadraticCurveTo(-2.5, -2.5, 0, -30)
      fCtx.fill()
      fCtx.restore()
    }
  }
  flareSprite = f

  // 3. Intricate 6-pointed crystalline snowflake
  const c = document.createElement('canvas')
  c.width = 48
  c.height = 48
  const cCtx = c.getContext('2d')
  if (cCtx) {
    cCtx.translate(24, 24)
    cCtx.strokeStyle = 'rgba(255, 255, 255, 0.95)'
    cCtx.lineCap = 'round'
    for (let i = 0; i < 6; i++) {
      cCtx.save()
      cCtx.rotate((i * Math.PI) / 3)
      cCtx.lineWidth = 1.6
      cCtx.beginPath()
      cCtx.moveTo(0, 0)
      cCtx.lineTo(0, -19)
      cCtx.stroke()

      cCtx.lineWidth = 1.1
      cCtx.beginPath()
      cCtx.moveTo(0, -8)
      cCtx.lineTo(-4.5, -12.5)
      cCtx.moveTo(0, -8)
      cCtx.lineTo(4.5, -12.5)
      cCtx.moveTo(0, -13.5)
      cCtx.lineTo(-3.5, -17)
      cCtx.moveTo(0, -13.5)
      cCtx.lineTo(3.5, -17)
      cCtx.stroke()
      cCtx.restore()
    }
  }
  crystalSprite = c
}

// --- Canvas & Animation State ---
let rafId: number | null = null
let resizeObserver: ResizeObserver | null = null
let width = 800
let height = 600
let dpr = 1

// 3D Camera & Tree Rotation
let treeAngle = 0
let treeVelocity = 0.0042
const baseVelocity = 0.0042
let cameraPitch = 0.06
let isDragging = false
let lastDragX = 0
let lastDragY = 0
let dragDistance = 0
let twinkleWaveTime = -1

// Mouse State
let mouseX = -9999
let mouseY = -9999
let prevMouseX = -9999
let prevMouseY = -9999
let mouseVx = 0
let mouseVy = 0

// --- Scene Entities ---
interface Star {
  x: number
  y: number
  r: number
  phase: number
  speed: number
  hasFlare: boolean
}

interface ShootingStar {
  x: number
  y: number
  vx: number
  vy: number
  life: number
  maxLife: number
}

interface TreePoint {
  yNorm: number
  angle: number
  radius: number
  size: number
  colorIdx: number
  phase: number
  type: 'needle' | 'frost' | 'ribbonA' | 'ribbonB' | 'ornament'
}

interface Ember {
  x: number
  y: number
  vy: number
  vx: number
  life: number
  maxLife: number
  size: number
}

interface Snowflake {
  x: number
  y: number
  layer: 0 | 1 | 2
  r: number
  vy: number
  vx: number
  rot: number
  vRot: number
  alpha: number
  swayPhase: number
}

interface FireworkRocket {
  x: number
  y: number
  vy: number
  vx: number
  targetY: number
  color: string
  trail: { x: number; y: number }[]
}

interface Spark {
  x: number
  y: number
  vx: number
  vy: number
  life: number
  maxLife: number
  size: number
  color: string
  gravity: number
  drag: number
}

interface Shockwave {
  x: number
  y: number
  r: number
  maxR: number
  alpha: number
  color: string
}

interface WishMeteor {
  x: number
  y: number
  tx: number
  ty: number
  progress: number
  text: string
  trail: { x: number; y: number }[]
  rippleAlpha: number
}

interface SkyLantern {
  x: number
  y: number
  vx: number
  vy: number
  swayPhase: number
  text: string
  alpha: number
  scale: number
}

interface GiftBox {
  offsetX: number // relative to tree center
  offsetY: number // relative to hill base
  w: number
  h: number
  boxColor: string
  ribbonColor: string
  bounce: number
  lidPop: number
  screenX: number
  screenY: number
}

interface SantaSleigh {
  active: boolean
  x: number
  y: number
  vx: number
}

let stars: Star[] = []
let shootingStars: ShootingStar[] = []
let treePoints: TreePoint[] = []
let embers: Ember[] = []
let snowflakes: Snowflake[] = []
let rockets: FireworkRocket[] = []
let sparks: Spark[] = []
let shockwaves: Shockwave[] = []
let meteors: WishMeteor[] = []
let lanterns: SkyLantern[] = []
let gifts: GiftBox[] = []
let toastTimer: number | null = null
let santa: SantaSleigh = { active: false, x: -200, y: 120, vx: 2.2 }
let nextSantaTime = 6000

// --- Polyphonic Web Audio API Music Box ---
let audioCtx: AudioContext | null = null
let musicTimer: number | null = null
let noteIndex = 0

// [melodyFreq, bassFreq, beats]
const MUSIC_SCORE: [number, number, number][] = [
  // Jingle Bells
  [659.25, 261.63, 1], [659.25, 0, 1], [659.25, 196.0, 2],
  [659.25, 261.63, 1], [659.25, 0, 1], [659.25, 196.0, 2],
  [659.25, 261.63, 1], [783.99, 0, 1], [523.25, 261.63, 1.5], [587.33, 0, 0.5], [659.25, 196.0, 4],
  [698.46, 349.23, 1], [698.46, 0, 1], [698.46, 261.63, 1.5], [698.46, 0, 0.5],
  [698.46, 349.23, 1], [659.25, 0, 1], [659.25, 261.63, 1], [659.25, 0, 0.5], [659.25, 0, 0.5],
  [659.25, 196.0, 1], [587.33, 0, 1], [587.33, 293.66, 1], [659.25, 0, 1], [587.33, 196.0, 2], [783.99, 196.0, 2],
  // We Wish You a Merry Christmas
  [392.0, 196.0, 1], [523.25, 261.63, 1], [523.25, 0, 0.5], [587.33, 0, 0.5], [523.25, 0, 0.5], [493.88, 0, 0.5],
  [440.0, 220.0, 1], [440.0, 0, 1], [440.0, 220.0, 1],
  [587.33, 293.66, 1], [587.33, 0, 0.5], [659.25, 0, 0.5], [587.33, 0, 0.5], [523.25, 0, 0.5],
  [493.88, 196.0, 1], [392.0, 0, 1], [392.0, 196.0, 1],
  [659.25, 261.63, 1], [659.25, 0, 0.5], [698.46, 0, 0.5], [659.25, 0, 0.5], [587.33, 0, 0.5],
  [523.25, 261.63, 1], [440.0, 220.0, 1], [392.0, 196.0, 0.5], [392.0, 0, 0.5],
  [440.0, 220.0, 1], [587.33, 293.66, 1], [493.88, 196.0, 1], [523.25, 261.63, 3]
]

function ensureAudioContext(): AudioContext | null {
  if (typeof window === 'undefined') return null
  if (!audioCtx) {
    const Ctx = window.AudioContext || (window as unknown as { webkitAudioContext: typeof AudioContext }).webkitAudioContext
    if (Ctx) audioCtx = new Ctx()
  }
  if (audioCtx && audioCtx.state === 'suspended') {
    audioCtx.resume().catch(() => {})
  }
  return audioCtx
}

function playBellNote(freq: number, duration = 0.45, volume = 0.07) {
  if (freq <= 0) return
  const ctx = ensureAudioContext()
  if (!ctx) return
  const now = ctx.currentTime

  const osc = ctx.createOscillator()
  const overtone = ctx.createOscillator()
  const gain = ctx.createGain()
  const overtoneGain = ctx.createGain()

  osc.type = 'sine'
  osc.frequency.setValueAtTime(freq, now)

  overtone.type = 'triangle'
  overtone.frequency.setValueAtTime(freq * 2, now)
  overtoneGain.gain.setValueAtTime(volume * 0.22, now)
  overtoneGain.gain.exponentialRampToValueAtTime(0.0001, now + duration * 0.55)

  gain.gain.setValueAtTime(0.001, now)
  gain.gain.linearRampToValueAtTime(volume, now + 0.015)
  gain.gain.exponentialRampToValueAtTime(0.0001, now + duration)

  osc.connect(gain)
  overtone.connect(overtoneGain)
  overtoneGain.connect(gain)
  gain.connect(ctx.destination)

  osc.start(now)
  overtone.start(now)
  osc.stop(now + duration + 0.02)
  overtone.stop(now + duration + 0.02)
}

function playChime() {
  if (!musicEnabled.value) return
  ;[1046.5, 1318.51, 1567.98].forEach((n, idx) => {
    window.setTimeout(() => playBellNote(n, 0.45, 0.045), idx * 55)
  })
}

function playWishLaunchArpeggio() {
  if (!musicEnabled.value) return
  ;[523.25, 659.25, 783.99, 1046.5, 1318.51, 1567.98].forEach((n, idx) => {
    window.setTimeout(() => playBellNote(n, 0.55, 0.045), idx * 55)
  })
}

function playWishImpactChord() {
  if (!musicEnabled.value) return
  ;[523.25, 659.25, 783.99, 1046.5, 1567.98].forEach((n) => {
    playBellNote(n, 0.9, 0.04)
  })
}

function scheduleNextNote() {
  if (!musicEnabled.value) return
  const [melody, bass, beats] = MUSIC_SCORE[noteIndex % MUSIC_SCORE.length]
  playBellNote(melody, beats * 0.36, 0.065)
  if (bass > 0) playBellNote(bass, beats * 0.5, 0.032)
  noteIndex = (noteIndex + 1) % MUSIC_SCORE.length
  musicTimer = window.setTimeout(scheduleNextNote, beats * 280)
}

function toggleMusic() {
  musicEnabled.value = !musicEnabled.value
  if (musicEnabled.value) {
    ensureAudioContext()
    noteIndex = 0
    scheduleNextNote()
  } else if (musicTimer !== null) {
    clearTimeout(musicTimer)
    musicTimer = null
  }
}

// --- Initialization ---
function initStars() {
  const count = Math.min(220, Math.floor((width * height) / 5200))
  stars = Array.from({ length: count }, () => ({
    x: Math.random() * width,
    y: Math.random() * height * 0.78,
    r: Math.random() * 1.6 + 0.4,
    phase: Math.random() * Math.PI * 2,
    speed: 0.015 + Math.random() * 0.03,
    hasFlare: Math.random() < 0.12
  }))
}

function initTree() {
  treePoints = []
  const tiers = 7

  // 1. 7-tier volumetric pine needles (1,600+ particles)
  for (let i = 0; i < 1620; i++) {
    const tier = Math.floor(Math.random() * tiers)
    const localY = Math.random()
    const yNorm = (tier + localY) / tiers
    // Flaring tier profile: wider at bottom of each tier
    const tierFlare = 0.42 + localY * 0.58
    const maxR = (0.12 + yNorm * 0.88) * tierFlare
    const r = maxR * (0.3 + 0.7 * Math.sqrt(Math.random()))
    const isFrost = localY > 0.82 && r > maxR * 0.78 && Math.random() < 0.45

    treePoints.push({
      yNorm,
      angle: Math.random() * Math.PI * 2,
      radius: r,
      size: isFrost ? 2.2 : 1.7 + Math.random() * 2.1,
      colorIdx: Math.floor(Math.random() * 6),
      phase: Math.random() * Math.PI * 2,
      type: isFrost ? 'frost' : 'needle'
    })
  }

  // 2. Dual Spiral Energy Ribbons (180 points)
  const ribbonCount = 90
  for (let i = 0; i < ribbonCount; i++) {
    const yNorm = i / ribbonCount
    const angleA = yNorm * Math.PI * 2 * 6.0
    const angleB = angleA + Math.PI
    treePoints.push({
      yNorm,
      angle: angleA,
      radius: (0.12 + yNorm * 0.88) * 1.03,
      size: 3.0,
      colorIdx: 0,
      phase: i * 0.25,
      type: 'ribbonA'
    })
    treePoints.push({
      yNorm,
      angle: angleB,
      radius: (0.12 + yNorm * 0.88) * 1.03,
      size: 3.0,
      colorIdx: 0,
      phase: i * 0.25 + 1.5,
      type: 'ribbonB'
    })
  }

  // 3. Glossy Metallic Ornaments (64)
  for (let i = 0; i < 64; i++) {
    const yNorm = 0.1 + Math.random() * 0.86
    treePoints.push({
      yNorm,
      angle: Math.random() * Math.PI * 2,
      radius: (0.12 + yNorm * 0.88) * 0.98,
      size: 4.5 + Math.random() * 2.8,
      colorIdx: Math.floor(Math.random() * 5),
      phase: Math.random() * Math.PI * 2,
      type: 'ornament'
    })
  }

  // 4. Interactive Gift Boxes under the tree
  gifts = [
    { offsetX: -115, offsetY: 16, w: 38, h: 30, boxColor: '#dc2626', ribbonColor: '#fde047', bounce: 0, lidPop: 0, screenX: 0, screenY: 0 },
    { offsetX: -62, offsetY: 24, w: 32, h: 26, boxColor: '#2563eb', ribbonColor: '#f8fafc', bounce: 0, lidPop: 0, screenX: 0, screenY: 0 },
    { offsetX: 58, offsetY: 22, w: 40, h: 32, boxColor: '#16a34a', ribbonColor: '#f87171', bounce: 0, lidPop: 0, screenX: 0, screenY: 0 },
    { offsetX: 112, offsetY: 14, w: 30, h: 24, boxColor: '#9333ea', ribbonColor: '#fbbf24', bounce: 0, lidPop: 0, screenX: 0, screenY: 0 },
    { offsetX: 8, offsetY: 28, w: 34, h: 26, boxColor: '#eab308', ribbonColor: '#ef4444', bounce: 0, lidPop: 0, screenX: 0, screenY: 0 }
  ]
}

function createSnowflake(randomY = false): Snowflake {
  const layer = (Math.random() < 0.45 ? 0 : Math.random() < 0.78 ? 1 : 2) as 0 | 1 | 2
  const rBase = layer === 0 ? 2.2 : layer === 1 ? 2.6 : 6.5
  const speedBase = layer === 0 ? 0.5 : layer === 1 ? 1.15 : 1.75
  return {
    x: Math.random() * width,
    y: randomY ? Math.random() * height : -16,
    layer,
    r: rBase + Math.random() * 1.8,
    vy: speedBase + Math.random() * 0.55,
    vx: (Math.random() - 0.5) * 0.35,
    rot: Math.random() * Math.PI * 2,
    vRot: (Math.random() - 0.5) * 0.025,
    alpha: layer === 0 ? 0.25 : layer === 1 ? 0.65 : 0.9,
    swayPhase: Math.random() * Math.PI * 2
  }
}

function syncSnowCount() {
  const target = SNOW_DENSITY[snowDensity.value].count
  while (snowflakes.length < target) snowflakes.push(createSnowflake(true))
  if (snowflakes.length > target) snowflakes.length = target
}

function setSnowDensity(key: SnowDensityKey) {
  snowDensity.value = key
  syncSnowCount()
}

function showToast(text: string) {
  activeToast.value = { text, id: Date.now() }
  if (toastTimer !== null) clearTimeout(toastTimer)
  toastTimer = window.setTimeout(() => {
    activeToast.value = null
  }, 5000)
}

// --- Effects ---
function burstFirework(x: number, y: number, count = 64) {
  const palette = themeConfig.value.fireworks
  const baseColor = palette[Math.floor(Math.random() * palette.length)]
  shockwaves.push({ x, y, r: 4, maxR: 78, alpha: 0.75, color: baseColor })

  for (let i = 0; i < count; i++) {
    const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.15
    const isInner = i % 3 === 0
    const speed = (isInner ? 1.8 : 3.2) + Math.random() * 2.6
    sparks.push({
      x,
      y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,
      life: 0,
      maxLife: 48 + Math.random() * 34,
      size: 2.2 + Math.random() * 2.2,
      color: isInner ? '#ffffff' : palette[Math.floor(Math.random() * palette.length)],
      gravity: 0.048,
      drag: 0.975
    })
  }
}

function launchRocket(tx: number, ty: number) {
  const palette = themeConfig.value.fireworks
  rockets.push({
    x: tx + (Math.random() - 0.5) * 40,
    y: height * 0.92,
    vx: (Math.random() - 0.5) * 0.6,
    vy: -9.5 - Math.random() * 2.5,
    targetY: Math.min(ty, height * 0.55),
    color: palette[Math.floor(Math.random() * palette.length)],
    trail: []
  })
}

function launchFestiveFireworks() {
  playChime()
  for (let i = 0; i < 4; i++) {
    window.setTimeout(() => {
      launchRocket(width * (0.2 + Math.random() * 0.6), height * (0.14 + Math.random() * 0.25))
    }, i * 190)
  }
}

function triggerSanta() {
  santa = { active: true, x: -180, y: height * (0.14 + Math.random() * 0.12), vx: 2.4 }
  playChime()
}

function submitWish() {
  const trimmed = wishText.value.trim()
  if (!trimmed) return
  wishText.value = ''
  playWishLaunchArpeggio()

  const treeHeight = Math.min(height * 0.65, 540)
  const starTopY = height * 0.85 - treeHeight - 10
  meteors.push({
    x: width * 0.5,
    y: height * 0.9,
    tx: width * 0.5,
    ty: starTopY,
    progress: 0,
    text: trimmed,
    trail: [],
    rippleAlpha: 1
  })
}

// --- Rendering ---
function drawSkyAndMoon(ctx: CanvasRenderingContext2D, t: number) {
  const cfg = themeConfig.value
  const grad = ctx.createLinearGradient(0, 0, 0, height)
  grad.addColorStop(0, cfg.bgTop)
  grad.addColorStop(0.55, cfg.bgMid)
  grad.addColorStop(1, cfg.bgBottom)
  ctx.fillStyle = grad
  ctx.fillRect(0, 0, width, height)

  // Glowing Full Moon
  const moonX = width * 0.16
  const moonY = height * 0.17
  const moonR = Math.min(width, height) * 0.042

  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  const halo = ctx.createRadialGradient(moonX, moonY, moonR * 0.5, moonX, moonY, moonR * 4.5)
  halo.addColorStop(0, 'rgba(254, 249, 195, 0.35)')
  halo.addColorStop(0.4, 'rgba(186, 230, 253, 0.12)')
  halo.addColorStop(1, 'transparent')
  ctx.fillStyle = halo
  ctx.beginPath()
  ctx.arc(moonX, moonY, moonR * 4.5, 0, Math.PI * 2)
  ctx.fill()
  ctx.restore()

  ctx.fillStyle = '#fefce8'
  ctx.beginPath()
  ctx.arc(moonX, moonY, moonR, 0, Math.PI * 2)
  ctx.fill()

  // Multi-band shimmering Aurora Borealis
  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  const bands = [cfg.aurora1, cfg.aurora2, cfg.aurora3]
  for (let b = 0; b < 3; b++) {
    ctx.beginPath()
    const baseY = height * (0.14 + b * 0.08)
    ctx.moveTo(0, baseY)
    for (let x = 0; x <= width; x += 36) {
      const wave =
        Math.sin(x * 0.0045 + t * 0.0007 + b * 1.8) * 32 +
        Math.cos(x * 0.01 - t * 0.0004) * 16
      ctx.lineTo(x, baseY + wave)
    }
    ctx.lineTo(width, baseY + 150)
    ctx.lineTo(0, baseY + 150)
    ctx.closePath()
    const aGrad = ctx.createLinearGradient(0, baseY - 30, 0, baseY + 150)
    aGrad.addColorStop(0, 'transparent')
    aGrad.addColorStop(0.35, bands[b])
    aGrad.addColorStop(1, 'transparent')
    ctx.fillStyle = aGrad
    ctx.fill()
  }
  ctx.restore()
}

function drawStarsAndShooting(ctx: CanvasRenderingContext2D, t: number) {
  for (const s of stars) {
    s.phase += s.speed
    const alpha = 0.3 + 0.7 * (0.5 + 0.5 * Math.sin(s.phase))
    ctx.fillStyle = `rgba(255, 255, 255, ${alpha.toFixed(2)})`
    ctx.beginPath()
    ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2)
    ctx.fill()

    if (s.hasFlare && flareSprite && alpha > 0.8) {
      ctx.save()
      ctx.globalCompositeOperation = 'lighter'
      ctx.globalAlpha = (alpha - 0.8) * 2.5
      ctx.drawImage(flareSprite, s.x - 10, s.y - 10, 20, 20)
      ctx.restore()
    }
  }

  // Periodic shooting stars
  if (Math.random() < 0.004 && shootingStars.length < 2) {
    shootingStars.push({
      x: width * (0.2 + Math.random() * 0.6),
      y: height * (0.05 + Math.random() * 0.2),
      vx: 6 + Math.random() * 4,
      vy: 2.5 + Math.random() * 2,
      life: 0,
      maxLife: 32
    })
  }

  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  for (let i = shootingStars.length - 1; i >= 0; i--) {
    const st = shootingStars[i]
    st.x += st.vx
    st.y += st.vy
    st.life++
    const alpha = 1 - st.life / st.maxLife
    ctx.strokeStyle = `rgba(224, 242, 254, ${alpha})`
    ctx.lineWidth = 2
    ctx.beginPath()
    ctx.moveTo(st.x, st.y)
    ctx.lineTo(st.x - st.vx * 5, st.y - st.vy * 5)
    ctx.stroke()
    if (st.life >= st.maxLife) shootingStars.splice(i, 1)
  }
  ctx.restore()

  // Flying Santa & Reindeer Sleigh
  if (!santa.active && t > nextSantaTime) {
    santa = { active: true, x: -240, y: height * (0.14 + Math.random() * 0.12), vx: 2.1 }
    nextSantaTime = t + 28000
  }
  if (santa.active) {
    santa.x += santa.vx
    const sy = santa.y + Math.sin(t * 0.0035) * 7
    drawSantaSleigh(ctx, santa.x, sy, t)

    // Shimmering golden stardust wake behind runners
    if (Math.random() < 0.85) {
      sparks.push({
        x: santa.x - 42,
        y: sy + 10 + (Math.random() - 0.5) * 6,
        vx: -0.8 + (Math.random() - 0.5) * 0.6,
        vy: (Math.random() - 0.5) * 0.5,
        life: 0,
        maxLife: 32,
        size: 2.1,
        color: Math.random() < 0.6 ? '#fde047' : '#fef9c3',
        gravity: 0.01,
        drag: 0.96
      })
    }

    if (santa.x > width + 240) santa.active = false
  }
}

function drawSantaSleigh(ctx: CanvasRenderingContext2D, sx: number, sy: number, t: number) {
  ctx.save()
  ctx.translate(sx, sy)

  // 1. Golden glowing reins from reindeer to Santa
  ctx.strokeStyle = 'rgba(253, 224, 71, 0.75)'
  ctx.lineWidth = 1.2
  ctx.beginPath()
  ctx.moveTo(118, -4)
  ctx.quadraticCurveTo(60, 8, 6, -4)
  ctx.stroke()

  // 2. 3 Animated Galloping Reindeer
  for (let r = 0; r < 3; r++) {
    const rx = 50 + r * 36
    const gallop = Math.sin(t * 0.012 + r * 1.1)
    const ry = gallop * 3.5

    ctx.save()
    ctx.translate(rx, ry)

    // Body
    ctx.fillStyle = '#78350f'
    ctx.beginPath()
    ctx.ellipse(0, 0, 11, 5.5, 0, 0, Math.PI * 2)
    ctx.fill()

    // Articulated running legs
    ctx.strokeStyle = '#78350f'
    ctx.lineWidth = 2.2
    ctx.lineCap = 'round'
    const legA = gallop * 0.55
    const legB = -gallop * 0.55
    ctx.beginPath()
    // Back legs
    ctx.moveTo(-7, 3)
    ctx.lineTo(-7 + Math.sin(legA) * 7, 11)
    ctx.moveTo(-5, 3)
    ctx.lineTo(-5 + Math.sin(legB) * 7, 11)
    // Front legs
    ctx.moveTo(7, 3)
    ctx.lineTo(7 + Math.sin(legB) * 7, 11)
    ctx.moveTo(9, 3)
    ctx.lineTo(9 + Math.sin(legA) * 7, 11)
    ctx.stroke()

    // Neck & Head
    ctx.fillStyle = '#92400e'
    ctx.beginPath()
    ctx.moveTo(7, -2)
    ctx.lineTo(13, -11)
    ctx.lineTo(18, -10)
    ctx.lineTo(11, 1)
    ctx.closePath()
    ctx.fill()

    // Head snout
    ctx.beginPath()
    ctx.ellipse(16, -10, 4.5, 2.8, 0.2, 0, Math.PI * 2)
    ctx.fill()

    // Branching Antlers
    ctx.strokeStyle = '#d6d3d1'
    ctx.lineWidth = 1.2
    ctx.beginPath()
    ctx.moveTo(13, -12)
    ctx.lineTo(10, -20)
    ctx.moveTo(11.5, -16)
    ctx.lineTo(14, -18)
    ctx.moveTo(14, -12)
    ctx.lineTo(15, -19)
    ctx.stroke()

    // Golden harness collar + tiny bell
    ctx.strokeStyle = '#fbbf24'
    ctx.lineWidth = 1.6
    ctx.beginPath()
    ctx.moveTo(6, -4)
    ctx.lineTo(9, 3)
    ctx.stroke()
    ctx.fillStyle = '#fef08a'
    ctx.beginPath()
    ctx.arc(9, 4, 1.5, 0, Math.PI * 2)
    ctx.fill()

    // Rudolph's glowing red nose on lead reindeer (r === 2)
    if (r === 2) {
      ctx.save()
      ctx.globalCompositeOperation = 'lighter'
      const noseGlow = ctx.createRadialGradient(20.5, -10, 0.5, 20.5, -10, 7)
      noseGlow.addColorStop(0, '#ff2a2a')
      noseGlow.addColorStop(0.5, 'rgba(239, 68, 68, 0.5)')
      noseGlow.addColorStop(1, 'transparent')
      ctx.fillStyle = noseGlow
      ctx.beginPath()
      ctx.arc(20.5, -10, 7, 0, Math.PI * 2)
      ctx.fill()
      ctx.restore()

      ctx.fillStyle = '#ef4444'
      ctx.beginPath()
      ctx.arc(20.5, -10, 1.8, 0, Math.PI * 2)
      ctx.fill()
    }

    ctx.restore()
  }

  // 3. Ornate Curved Red-and-Gold Sleigh + Gift Sack
  // Velvet Gift Sack at back
  ctx.fillStyle = '#7f1d1d'
  ctx.beginPath()
  ctx.arc(-20, -8, 10, 0, Math.PI * 2)
  ctx.fill()
  ctx.fillStyle = '#22c55e'
  ctx.fillRect(-25, -17, 6, 6)
  ctx.fillStyle = '#fbbf24'
  ctx.fillRect(-18, -18, 6, 6)

  // Sleigh body
  ctx.fillStyle = '#b91c1c'
  ctx.beginPath()
  ctx.moveTo(-30, 4)
  ctx.quadraticCurveTo(-10, 12, 16, 4)
  ctx.lineTo(12, -8)
  ctx.quadraticCurveTo(0, -3, -12, -6)
  ctx.lineTo(-28, -8)
  ctx.closePath()
  ctx.fill()

  // Gold trim & curled runners
  ctx.strokeStyle = '#fbbf24'
  ctx.lineWidth = 2.2
  ctx.beginPath()
  ctx.moveTo(-34, 10)
  ctx.lineTo(16, 10)
  ctx.quadraticCurveTo(24, 10, 22, 3)
  ctx.stroke()
  ctx.beginPath()
  ctx.moveTo(-22, 6)
  ctx.lineTo(-22, 10)
  ctx.moveTo(6, 6)
  ctx.lineTo(6, 10)
  ctx.stroke()

  // 4. Detailed Santa Claus
  // Red coat torso
  ctx.fillStyle = '#dc2626'
  ctx.beginPath()
  ctx.ellipse(-2, -10, 8, 9, 0, 0, Math.PI * 2)
  ctx.fill()
  // Black belt + gold buckle
  ctx.fillStyle = '#111827'
  ctx.fillRect(-9, -10, 14, 3)
  ctx.fillStyle = '#fbbf24'
  ctx.fillRect(-3, -10.5, 4, 4)
  // Rosy face
  ctx.fillStyle = '#fed7aa'
  ctx.beginPath()
  ctx.arc(0, -21, 5, 0, Math.PI * 2)
  ctx.fill()
  // Fluffy white beard
  ctx.fillStyle = '#ffffff'
  ctx.beginPath()
  ctx.arc(1, -17, 5.5, 0, Math.PI)
  ctx.fill()
  // Red hat + white pom-pom
  ctx.fillStyle = '#dc2626'
  ctx.beginPath()
  ctx.moveTo(-5, -23)
  ctx.lineTo(5, -23)
  ctx.lineTo(-6, -31)
  ctx.closePath()
  ctx.fill()
  ctx.fillStyle = '#ffffff'
  ctx.beginPath()
  ctx.arc(-7, -31, 2.5, 0, Math.PI * 2)
  ctx.fill()
  // Waving arm
  const wave = Math.sin(t * 0.01) * 0.35
  ctx.strokeStyle = '#dc2626'
  ctx.lineWidth = 3.2
  ctx.beginPath()
  ctx.moveTo(-6, -14)
  ctx.lineTo(-14, -20 + wave * 8)
  ctx.stroke()

  ctx.restore()
}

function drawHillsAndForest(ctx: CanvasRenderingContext2D, t: number) {
  const cfg = themeConfig.value
  const backY = height * 0.82

  // Distant snowy pine forest silhouette
  ctx.fillStyle = cfg.hillBack
  ctx.beginPath()
  ctx.moveTo(0, height)
  ctx.lineTo(0, backY)
  for (let x = 0; x <= width; x += 28) {
    const treeH = 14 + Math.sin(x * 0.13) * 10 + Math.cos(x * 0.07) * 8
    ctx.lineTo(x + 14, backY - treeH)
    ctx.lineTo(x + 28, backY)
  }
  ctx.lineTo(width, height)
  ctx.closePath()
  ctx.fill()

  // Foreground snow hill
  const frontY = height * 0.87
  ctx.beginPath()
  ctx.moveTo(0, height)
  ctx.lineTo(0, frontY)
  ctx.quadraticCurveTo(width * 0.25, frontY - 32, width * 0.5, frontY + 4)
  ctx.quadraticCurveTo(width * 0.78, frontY + 34, width, frontY - 14)
  ctx.lineTo(width, height)
  ctx.closePath()
  ctx.fillStyle = cfg.hillFront
  ctx.fill()

  ctx.beginPath()
  ctx.moveTo(0, frontY)
  ctx.quadraticCurveTo(width * 0.25, frontY - 32, width * 0.5, frontY + 4)
  ctx.quadraticCurveTo(width * 0.78, frontY + 34, width, frontY - 14)
  ctx.strokeStyle = cfg.hillHighlight
  ctx.lineWidth = 2
  ctx.stroke()

  // Warm shimmering light reflection pool beneath the tree
  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  const poolX = width * 0.5
  const poolY = height * 0.88
  const pulse = 0.85 + 0.15 * Math.sin(t * 0.003)
  const poolGrad = ctx.createRadialGradient(poolX, poolY, 6, poolX, poolY, width * 0.18 * pulse)
  poolGrad.addColorStop(0, cfg.starGlow + '55')
  poolGrad.addColorStop(0.5, cfg.ribbonA + '22')
  poolGrad.addColorStop(1, 'transparent')
  ctx.fillStyle = poolGrad
  ctx.beginPath()
  ctx.ellipse(poolX, poolY, width * 0.2, 28, 0, 0, Math.PI * 2)
  ctx.fill()
  ctx.restore()
}

function drawStarTopper(ctx: CanvasRenderingContext2D, cx: number, cy: number, treeHeight: number, t: number) {
  const cfg = themeConfig.value
  const outerR = Math.min(25, Math.max(15, treeHeight * 0.042))
  const innerR = outerR * 0.42
  const rot = Math.sin(t * 0.0012) * 0.14

  ctx.save()
  ctx.translate(cx, cy)

  // Delicate crisp lens-flare glint
  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  if (glowSprite) {
    const gSize = outerR * 3.6
    ctx.globalAlpha = 0.55
    ctx.drawImage(glowSprite, -gSize / 2, -gSize / 2, gSize, gSize)
  }
  if (flareSprite) {
    const fSize = outerR * 3.2
    ctx.globalAlpha = 0.7
    ctx.drawImage(flareSprite, -fSize / 2, -fSize / 2, fSize, fSize)
  }
  ctx.restore()

  // Faceted 3D golden star (beveled triangles from center)
  ctx.rotate(rot)
  const pts: { x: number; y: number }[] = []
  for (let i = 0; i < 10; i++) {
    const r = i % 2 === 0 ? outerR : innerR
    const a = (i * Math.PI) / 5 - Math.PI / 2
    pts.push({ x: Math.cos(a) * r, y: Math.sin(a) * r })
  }

  for (let i = 0; i < 10; i++) {
    const p1 = pts[i]
    const p2 = pts[(i + 1) % 10]
    ctx.beginPath()
    ctx.moveTo(0, 0)
    ctx.lineTo(p1.x, p1.y)
    ctx.lineTo(p2.x, p2.y)
    ctx.closePath()
    ctx.fillStyle = i % 2 === 0 ? cfg.starCore : cfg.starGlow
    ctx.fill()
  }

  // Orbiting tiny sparkle motes
  ctx.globalCompositeOperation = 'lighter'
  for (let i = 0; i < 3; i++) {
    const a = t * 0.003 + (i * Math.PI * 2) / 3
    const mx = Math.cos(a) * outerR * 1.25
    const my = Math.sin(a) * outerR * 0.85
    ctx.fillStyle = '#fef9c3'
    ctx.beginPath()
    ctx.arc(mx, my, 1.5, 0, Math.PI * 2)
    ctx.fill()
  }

  ctx.restore()
}

function drawTreeAndGifts(ctx: CanvasRenderingContext2D, t: number) {
  const cfg = themeConfig.value
  const cx = width * 0.5
  const treeHeight = Math.min(height * 0.65, 540)
  const treeTopY = height * 0.85 - treeHeight
  const maxRadius = Math.min(width * 0.28, treeHeight * 0.45)
  const fov = 540

  // Trunk & Festive Velvet Tree Skirt
  const trunkW = maxRadius * 0.14
  const trunkH = treeHeight * 0.08
  ctx.fillStyle = '#3b2314'
  ctx.fillRect(cx - trunkW / 2, treeTopY + treeHeight - 6, trunkW, trunkH)

  ctx.fillStyle = '#991b1b'
  ctx.beginPath()
  ctx.ellipse(cx, treeTopY + treeHeight + trunkH - 4, maxRadius * 0.46, 12, 0, 0, Math.PI * 2)
  ctx.fill()
  ctx.strokeStyle = '#fbbf24'
  ctx.lineWidth = 1.6
  ctx.stroke()

  // Lush 7-tier shaded evergreen silhouette core
  const coreTiers = 7
  for (let tier = coreTiers - 1; tier >= 0; tier--) {
    const tTop = treeTopY + (tier / coreTiers) * treeHeight * 0.92
    const tBot = treeTopY + ((tier + 1.15) / coreTiers) * treeHeight
    const tW = maxRadius * (0.22 + (tier / coreTiers) * 0.82)
    const tierGrad = ctx.createLinearGradient(cx, tTop, cx, tBot)
    tierGrad.addColorStop(0, cfg.needles[1])
    tierGrad.addColorStop(1, cfg.needles[0])
    ctx.fillStyle = tierGrad
    ctx.beginPath()
    ctx.moveTo(cx, tTop)
    ctx.quadraticCurveTo(cx + tW * 0.65, (tTop + tBot) * 0.55, cx + tW, tBot - 6)
    ctx.quadraticCurveTo(cx, tBot + 10, cx - tW, tBot - 6)
    ctx.quadraticCurveTo(cx - tW * 0.65, (tTop + tBot) * 0.55, cx, tTop)
    ctx.closePath()
    ctx.globalAlpha = 0.82
    ctx.fill()
  }
  ctx.globalAlpha = 1

  // Project 3D points with cameraPitch
  const projected: { x: number; y: number; z: number; scale: number; p: TreePoint }[] = []
  for (const p of treePoints) {
    const a = p.angle + treeAngle
    const r = p.radius * maxRadius
    const x3d = Math.cos(a) * r
    const z3d = Math.sin(a) * r
    const y3d = treeTopY + p.yNorm * treeHeight + z3d * cameraPitch
    const scale = fov / (fov + z3d + maxRadius * 0.65)
    projected.push({ x: cx + x3d * scale, y: y3d, z: z3d, scale, p })
  }

  projected.sort((a, b) => b.z - a.z)

  const waveActive = twinkleWaveTime >= 0
  const waveProgress = waveActive ? (t - twinkleWaveTime) / 900 : 0
  if (waveActive && waveProgress > 1.3) twinkleWaveTime = -1

  // Draw needles & frost
  for (const item of projected) {
    const { x, y, scale, p } = item
    if (p.type !== 'needle' && p.type !== 'frost') continue

    // Mouse hover excitation
    const hoverDist = Math.hypot(x - mouseX, y - mouseY)
    const hoverBoost = hoverDist < 65 ? (1 - hoverDist / 65) * 0.9 : 0

    let waveBoost = 0
    if (waveActive) {
      const dist = Math.abs(p.yNorm - (1 - waveProgress))
      if (dist < 0.16) waveBoost = (1 - dist / 0.16) * 1.2
    }

    ctx.fillStyle = p.type === 'frost' ? '#e0f2fe' : cfg.needles[p.colorIdx % cfg.needles.length]
    ctx.globalAlpha = Math.min(1, 0.55 + 0.35 * scale + hoverBoost * 0.4 + waveBoost * 0.3)
    ctx.beginPath()
    ctx.arc(x, y, p.size * scale * (1 + hoverBoost * 0.5 + waveBoost * 0.3), 0, Math.PI * 2)
    ctx.fill()
  }

  // Draw additive glowing ribbons & ornaments
  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  for (const item of projected) {
    const { x, y, scale, p } = item
    if (p.type === 'needle' || p.type === 'frost') continue

    let modeAlpha = 0.85
    let colorOverride: string | null = null

    if (lightMode.value === 'spiral') {
      const chase = Math.sin(p.yNorm * 12 - t * 0.006 + p.phase * 0.2)
      modeAlpha = 0.45 + 0.55 * Math.max(0, chase)
    } else if (lightMode.value === 'breath') {
      modeAlpha = 0.35 + 0.65 * (0.5 + 0.5 * Math.sin(t * 0.0025))
    } else if (lightMode.value === 'rainbow') {
      const hue = (p.yNorm * 360 + t * 0.12) % 360
      colorOverride = `hsl(${hue}, 92%, 65%)`
    } else if (lightMode.value === 'twinkle') {
      modeAlpha = 0.25 + 0.75 * Math.pow(0.5 + 0.5 * Math.sin(t * 0.008 + p.phase * 4), 2)
    }

    if (p.type === 'ribbonA' || p.type === 'ribbonB') {
      const color = colorOverride || (p.type === 'ribbonA' ? cfg.ribbonA : cfg.ribbonB)
      ctx.globalAlpha = modeAlpha
      ctx.fillStyle = color
      ctx.beginPath()
      ctx.arc(x, y, p.size * scale, 0, Math.PI * 2)
      ctx.fill()
      if (glowSprite) {
        const gs = p.size * scale * 4.5
        ctx.globalAlpha = modeAlpha * 0.45
        ctx.drawImage(glowSprite, x - gs / 2, y - gs / 2, gs, gs)
      }
    } else if (p.type === 'ornament') {
      const color = colorOverride || cfg.ornaments[p.colorIdx % cfg.ornaments.length]
      const r = p.size * scale
      ctx.globalAlpha = 0.95
      ctx.fillStyle = color
      ctx.beginPath()
      ctx.arc(x, y, r, 0, Math.PI * 2)
      ctx.fill()

      ctx.fillStyle = 'rgba(255, 255, 255, 0.85)'
      ctx.beginPath()
      ctx.arc(x - r * 0.3, y - r * 0.3, r * 0.28, 0, Math.PI * 2)
      ctx.fill()
    }
  }
  ctx.restore()
  ctx.globalAlpha = 1

  // Rising golden magic embers
  if (Math.random() < 0.35 && embers.length < 45) {
    embers.push({
      x: cx + (Math.random() - 0.5) * maxRadius * 1.4,
      y: treeTopY + treeHeight * (0.4 + Math.random() * 0.5),
      vx: (Math.random() - 0.5) * 0.4,
      vy: -0.6 - Math.random() * 0.8,
      life: 0,
      maxLife: 70 + Math.random() * 40,
      size: 1.5 + Math.random() * 1.5
    })
  }
  ctx.save()
  ctx.globalCompositeOperation = 'lighter'
  for (let i = embers.length - 1; i >= 0; i--) {
    const e = embers[i]
    e.x += e.vx + Math.sin(t * 0.004 + i) * 0.2
    e.y += e.vy
    e.life++
    const alpha = Math.sin((e.life / e.maxLife) * Math.PI)
    ctx.globalAlpha = alpha * 0.8
    ctx.fillStyle = '#fde047'
    ctx.beginPath()
    ctx.arc(e.x, e.y, e.size, 0, Math.PI * 2)
    ctx.fill()
    if (e.life >= e.maxLife) embers.splice(i, 1)
  }
  ctx.restore()

  drawStarTopper(ctx, cx, treeTopY - 10, treeHeight, t)

  // Draw 5 Interactive Gift Boxes
  const baseHillY = height * 0.86
  for (const g of gifts) {
    if (g.bounce > 0) g.bounce *= 0.88
    if (g.lidPop > 0) g.lidPop *= 0.92
    const gx = cx + g.offsetX
    const gy = baseHillY + g.offsetY - g.bounce
    g.screenX = gx
    g.screenY = gy

    ctx.save()
    ctx.translate(gx, gy)
    // Box body
    ctx.fillStyle = g.boxColor
    ctx.fillRect(-g.w / 2, -g.h, g.w, g.h)
    // Vertical ribbon
    ctx.fillStyle = g.ribbonColor
    ctx.fillRect(-3, -g.h, 6, g.h)
    // Lid
    ctx.save()
    ctx.translate(0, -g.h - g.lidPop)
    ctx.fillStyle = g.boxColor
    ctx.fillRect(-g.w / 2 - 2, -7, g.w + 4, 8)
    ctx.fillStyle = g.ribbonColor
    ctx.fillRect(-3, -7, 6, 8)
    // Bow
    ctx.beginPath()
    ctx.arc(-5, -10, 4, 0, Math.PI * 2)
    ctx.arc(5, -10, 4, 0, Math.PI * 2)
    ctx.fill()
    ctx.restore()
    ctx.restore()
  }
}

function drawSnow(ctx: CanvasRenderingContext2D, t: number) {
  for (const f of snowflakes) {
    const dx = f.x - mouseX
    const dy = f.y - mouseY
    const dist = Math.hypot(dx, dy)
    if (dist < 150 && dist > 1) {
      const force = (1 - dist / 150) * (f.layer + 1) * 0.45
      f.vx += (dx / dist) * force + mouseVx * 0.045
      f.vy += (dy / dist) * force * 0.3
    }

    f.vx *= 0.96
    f.x += f.vx + Math.sin(t * 0.0014 + f.swayPhase) * (0.25 + f.layer * 0.2)
    f.y += f.vy
    f.rot += f.vRot

    if (f.y > height + 16) {
      f.y = -16
      f.x = Math.random() * width
      f.vy = (f.layer === 0 ? 0.5 : f.layer === 1 ? 1.15 : 1.75) + Math.random() * 0.55
    }
    if (f.x < -16) f.x = width + 16
    if (f.x > width + 16) f.x = -16

    ctx.save()
    ctx.globalAlpha = f.alpha
    if (f.layer === 2 && crystalSprite) {
      ctx.translate(f.x, f.y)
      ctx.rotate(f.rot)
      const s = f.r * 2.2
      ctx.drawImage(crystalSprite, -s / 2, -s / 2, s, s)
    } else {
      ctx.fillStyle = '#ffffff'
      ctx.beginPath()
      ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2)
      ctx.fill()
    }
    ctx.restore()
  }
  ctx.globalAlpha = 1
}

function drawParticlesAndCursor(ctx: CanvasRenderingContext2D) {
  ctx.save()
  ctx.globalCompositeOperation = 'lighter'

  // Firework rockets
  for (let i = rockets.length - 1; i >= 0; i--) {
    const r = rockets[i]
    r.x += r.vx
    r.y += r.vy
    r.vy += 0.12
    r.trail.push({ x: r.x, y: r.y })
    if (r.trail.length > 10) r.trail.shift()

    for (let j = 0; j < r.trail.length; j++) {
      const pt = r.trail[j]
      ctx.globalAlpha = (j + 1) / r.trail.length
      ctx.fillStyle = r.color
      ctx.beginPath()
      ctx.arc(pt.x, pt.y, 2.2, 0, Math.PI * 2)
      ctx.fill()
    }

    if (r.y <= r.targetY || r.vy >= 0) {
      burstFirework(r.x, r.y, 68)
      rockets.splice(i, 1)
    }
  }

  // Shockwaves
  for (let i = shockwaves.length - 1; i >= 0; i--) {
    const sw = shockwaves[i]
    sw.r += 3.2
    sw.alpha *= 0.92
    ctx.globalAlpha = sw.alpha
    ctx.strokeStyle = sw.color
    ctx.lineWidth = 2
    ctx.beginPath()
    ctx.arc(sw.x, sw.y, sw.r, 0, Math.PI * 2)
    ctx.stroke()
    if (sw.r >= sw.maxR || sw.alpha < 0.04) shockwaves.splice(i, 1)
  }

  // Sparks
  for (let i = sparks.length - 1; i >= 0; i--) {
    const s = sparks[i]
    s.x += s.vx
    s.y += s.vy
    s.vy += s.gravity
    s.vx *= s.drag
    s.life++
    if (s.life >= s.maxLife) {
      sparks.splice(i, 1)
      continue
    }
    const alpha = 1 - s.life / s.maxLife
    ctx.globalAlpha = alpha
    ctx.fillStyle = s.color
    ctx.beginPath()
    ctx.arc(s.x, s.y, s.size * alpha, 0, Math.PI * 2)
    ctx.fill()
  }

  // Wish Meteors (curved spiral comet + magic-circle launch ripple)
  for (let i = meteors.length - 1; i >= 0; i--) {
    const m = meteors[i]
    m.progress += 0.022
    if (m.rippleAlpha > 0) {
      m.rippleAlpha *= 0.92
      ctx.globalAlpha = m.rippleAlpha
      ctx.strokeStyle = '#fde047'
      ctx.lineWidth = 2
      ctx.beginPath()
      ctx.ellipse(m.x, m.y, 48 * (1.2 - m.rippleAlpha), 16 * (1.2 - m.rippleAlpha), 0, 0, Math.PI * 2)
      ctx.stroke()
    }

    const ease = 1 - Math.pow(1 - Math.min(1, m.progress), 3)
    const cx = m.x + Math.sin(ease * Math.PI * 2) * 58 * (1 - ease)
    const cy = m.y + (m.ty - m.y) * ease

    m.trail.push({ x: cx, y: cy })
    if (m.trail.length > 20) m.trail.shift()

    for (let j = 0; j < m.trail.length; j++) {
      const pt = m.trail[j]
      ctx.globalAlpha = (j + 1) / m.trail.length
      ctx.fillStyle = j % 2 === 0 ? '#fde047' : '#38bdf8'
      ctx.beginPath()
      ctx.arc(pt.x, pt.y, 2 + (j / m.trail.length) * 3.5, 0, Math.PI * 2)
      ctx.fill()
    }

    if (m.progress >= 1) {
      // 2 expanding shockwaves + grand starburst + top-to-bottom tree cascade
      shockwaves.push({ x: m.tx, y: m.ty, r: 6, maxR: 110, alpha: 0.9, color: '#fde047' })
      burstFirework(m.tx, m.ty, 84)
      twinkleWaveTime = performance.now()
      playWishImpactChord()
      showToast(m.text)

      lanterns.push({
        x: m.tx + (Math.random() - 0.5) * 60,
        y: m.ty - 10,
        vx: (Math.random() - 0.5) * 0.25,
        vy: -0.45 - Math.random() * 0.2,
        swayPhase: Math.random() * Math.PI * 2,
        text: m.text,
        alpha: 1,
        scale: 1
      })
      if (lanterns.length > 6) lanterns.shift()
      meteors.splice(i, 1)
    }
  }

  // Floating Glowing Sky Lanterns (天灯)
  for (let i = lanterns.length - 1; i >= 0; i--) {
    const l = lanterns[i]
    l.x += l.vx + Math.sin(performance.now() * 0.0015 + l.swayPhase) * 0.25
    l.y += l.vy
    if (l.y < -60) {
      lanterns.splice(i, 1)
      continue
    }

    ctx.save()
    ctx.translate(l.x, l.y)
    if (glowSprite) {
      ctx.globalAlpha = 0.45
      ctx.drawImage(glowSprite, -24, -24, 48, 48)
    }
    ctx.globalAlpha = 0.92
    ctx.fillStyle = '#f59e0b'
    ctx.beginPath()
    ctx.moveTo(-9, -12)
    ctx.lineTo(9, -12)
    ctx.lineTo(6, 8)
    ctx.lineTo(-6, 8)
    ctx.closePath()
    ctx.fill()
    ctx.fillStyle = '#fef9c3'
    ctx.beginPath()
    ctx.arc(0, 4, 3, 0, Math.PI * 2)
    ctx.fill()

    ctx.globalCompositeOperation = 'source-over'
    ctx.fillStyle = 'rgba(254, 240, 138, 0.85)'
    ctx.font = '11px system-ui, sans-serif'
    ctx.textAlign = 'center'
    ctx.fillText(l.text.slice(0, 10), 0, 22)
    ctx.restore()
  }

  // Magic cursor halo
  if (mouseX > -900 && glowSprite) {
    ctx.globalAlpha = 0.28
    ctx.drawImage(glowSprite, mouseX - 28, mouseY - 28, 56, 56)
  }

  ctx.restore()
  ctx.globalAlpha = 1
}

function animate(t: number) {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  if (!isDragging) {
    treeVelocity += (baseVelocity - treeVelocity) * 0.035
    cameraPitch += (0.06 - cameraPitch) * 0.03
  }
  treeAngle += treeVelocity
  mouseVx *= 0.85
  mouseVy *= 0.85

  drawSkyAndMoon(ctx, t)
  drawStarsAndShooting(ctx, t)
  drawHillsAndForest(ctx, t)
  drawTreeAndGifts(ctx, t)
  drawSnow(ctx, t)
  drawParticlesAndCursor(ctx)

  rafId = requestAnimationFrame(animate)
}

// --- Pointer Handlers ---
function getLocalCoords(e: PointerEvent) {
  const rect = canvasRef.value?.getBoundingClientRect()
  if (!rect) return { x: 0, y: 0 }
  return { x: e.clientX - rect.left, y: e.clientY - rect.top }
}

function onPointerDown(e: PointerEvent) {
  isDragging = true
  lastDragX = e.clientX
  lastDragY = e.clientY
  dragDistance = 0
}

function onPointerMove(e: PointerEvent) {
  const { x, y } = getLocalCoords(e)
  prevMouseX = mouseX
  prevMouseY = mouseY
  mouseX = x
  mouseY = y
  if (prevMouseX > -9000) {
    mouseVx = mouseX - prevMouseX
    mouseVy = mouseY - prevMouseY
  }

  if (Math.random() < 0.7) {
    const palette = themeConfig.value.fireworks
    sparks.push({
      x: x + (Math.random() - 0.5) * 8,
      y: y + (Math.random() - 0.5) * 8,
      vx: (Math.random() - 0.5) * 0.9,
      vy: (Math.random() - 0.5) * 0.9 - 0.3,
      life: 0,
      maxLife: 24 + Math.random() * 14,
      size: 1.8 + Math.random() * 1.4,
      color: palette[Math.floor(Math.random() * palette.length)],
      gravity: 0.015,
      drag: 0.96
    })
  }

  if (isDragging) {
    const dx = e.clientX - lastDragX
    const dy = e.clientY - lastDragY
    lastDragX = e.clientX
    lastDragY = e.clientY
    dragDistance += Math.abs(dx) + Math.abs(dy)
    treeVelocity = dx * 0.0045
    cameraPitch = Math.max(-0.22, Math.min(0.28, cameraPitch + dy * 0.0012))
  }
}

function onPointerUp(e: PointerEvent) {
  if (!isDragging) return
  isDragging = false
  if (dragDistance < 8) {
    const { x, y } = getLocalCoords(e)

    // Check if user clicked any gift box
    for (const g of gifts) {
      if (Math.abs(x - g.screenX) <= g.w * 0.65 && y >= g.screenY - g.h - 14 && y <= g.screenY + 8) {
        g.bounce = 14
        g.lidPop = 18
        burstFirework(g.screenX, g.screenY - g.h, 36)
        playChime()
        showToast(BLESSINGS[Math.floor(Math.random() * BLESSINGS.length)])
        return
      }
    }

    // Otherwise launch firework rocket + trigger tree twinkle wave if near tree
    launchRocket(x, y)
    playChime()
    if (Math.abs(x - width * 0.5) < width * 0.24 && y > height * 0.15 && y < height * 0.88) {
      twinkleWaveTime = performance.now()
    }
  }
}

function onPointerLeave() {
  isDragging = false
  mouseX = -9999
  mouseY = -9999
}

function handleResize() {
  const stage = stageRef.value
  const canvas = canvasRef.value
  if (!stage || !canvas) return

  const rect = stage.getBoundingClientRect()
  width = Math.max(320, Math.floor(rect.width))
  height = Math.max(320, Math.floor(rect.height))
  dpr = Math.min(window.devicePixelRatio || 1, 2)

  canvas.width = width * dpr
  canvas.height = height * dpr
  canvas.style.width = `${width}px`
  canvas.style.height = `${height}px`

  const ctx = canvas.getContext('2d')
  if (ctx) ctx.setTransform(dpr, 0, 0, dpr, 0, 0)

  initStars()
  syncSnowCount()
}

onMounted(() => {
  createSprites()
  initTree()
  handleResize()

  if (stageRef.value && typeof ResizeObserver !== 'undefined') {
    resizeObserver = new ResizeObserver(() => handleResize())
    resizeObserver.observe(stageRef.value)
  }
  window.addEventListener('resize', handleResize)
  rafId = requestAnimationFrame(animate)
})

onUnmounted(() => {
  if (rafId !== null) cancelAnimationFrame(rafId)
  if (musicTimer !== null) clearTimeout(musicTimer)
  if (toastTimer !== null) clearTimeout(toastTimer)
  if (resizeObserver) resizeObserver.disconnect()
  window.removeEventListener('resize', handleResize)
  if (audioCtx) {
    audioCtx.close().catch(() => {})
    audioCtx = null
  }
})
</script>

<template>
  <div ref="stageRef" class="xmas-stage">
    <canvas
      ref="canvasRef"
      class="xmas-canvas"
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerup="onPointerUp"
      @pointerleave="onPointerLeave"
    />

    <!-- Floating Wish / Blessing Banner -->
    <transition name="wish-fade">
      <div v-if="activeToast" :key="activeToast.id" class="wish-banner" role="status">
        <Sparkles :size="14" :stroke-width="1.8" aria-hidden="true" />
        <span class="wish-content">{{ activeToast.text }}</span>
      </div>
    </transition>

    <!-- Architectural Cinema Lighting HUD -->
    <div class="hud-container" :class="{ collapsed: hudCollapsed }">
      <div class="hud-header">
        <span class="hud-title">
          <TreePine :size="15" :stroke-width="1.8" aria-hidden="true" />
          <span>冬夜舞台控制台</span>
        </span>
        <div class="hud-header-actions">
          <button
            type="button"
            class="icon-btn"
            :class="{ active: musicEnabled }"
            :aria-label="musicEnabled ? '关闭八音盒' : '开启八音盒'"
            title="八音盒开关"
            @click="toggleMusic"
          >
            <Volume2 v-if="musicEnabled" :size="14" :stroke-width="1.8" aria-hidden="true" />
            <VolumeX v-else :size="14" :stroke-width="1.8" aria-hidden="true" />
          </button>
          <button
            type="button"
            class="icon-btn"
            :aria-label="hudCollapsed ? '展开控制面板' : '收起控制面板'"
            :title="hudCollapsed ? '展开控制面板' : '收起控制面板'"
            @click="hudCollapsed = !hudCollapsed"
          >
            <ChevronDown v-if="hudCollapsed" :size="15" :stroke-width="1.8" aria-hidden="true" />
            <ChevronUp v-else :size="15" :stroke-width="1.8" aria-hidden="true" />
          </button>
        </div>
      </div>

      <div v-show="!hudCollapsed" class="hud-body">
        <div class="hud-section">
          <div class="section-label">THEME · 主题配色</div>
          <div class="chip-grid">
            <button
              v-for="t in THEMES"
              :key="t.key"
              type="button"
              class="chip-btn"
              :class="{ active: currentTheme === t.key }"
              @click="currentTheme = t.key"
            >
              {{ t.label }}
            </button>
          </div>
        </div>

        <div class="hud-section">
          <div class="section-label">LIGHTING · 灯光秀模式</div>
          <div class="chip-grid">
            <button
              v-for="m in LIGHT_MODES"
              :key="m.key"
              type="button"
              class="chip-btn"
              :class="{ active: lightMode === m.key }"
              @click="lightMode = m.key"
            >
              {{ m.label }}
            </button>
          </div>
        </div>

        <div class="hud-section">
          <div class="section-label">SNOWFALL · 雪花密度</div>
          <div class="chip-row">
            <button
              v-for="(cfg, key) in SNOW_DENSITY"
              :key="key"
              type="button"
              class="chip-btn"
              :class="{ active: snowDensity === key }"
              @click="setSnowDensity(key as SnowDensityKey)"
            >
              {{ cfg.label }}
            </button>
          </div>
        </div>

        <div class="action-row">
          <button type="button" class="stage-action-btn stage-action-btn--accent" @click="launchFestiveFireworks">
            <Sparkles :size="13" :stroke-width="1.9" aria-hidden="true" />
            <span>绽放礼花</span>
          </button>
          <button type="button" class="stage-action-btn" @click="triggerSanta">
            <Wand2 :size="13" :stroke-width="1.9" aria-hidden="true" />
            <span>召唤雪橇</span>
          </button>
        </div>

        <form class="wish-form" @submit.prevent="submitWish">
          <input
            v-model="wishText"
            type="text"
            maxlength="40"
            placeholder="写下愿望，放飞天灯..."
            class="wish-input"
          />
          <button type="submit" class="wish-submit" aria-label="放飞愿望">
            <Send :size="13" :stroke-width="2" aria-hidden="true" />
          </button>
        </form>
      </div>
    </div>

    <!-- Bottom Interaction Hint Pill -->
    <div class="hint-pill">
      移动鼠标吹雪 · 点击夜空放烟花 · 拖拽旋转视角 · 点击礼盒拆惊喜
    </div>
  </div>
</template>

<style scoped>
.xmas-stage {
  position: relative;
  width: 100%;
  min-height: calc(100vh - 59px);
  height: 100%;
  overflow: hidden;
  background: #06090e;
  user-select: none;
}

.xmas-canvas {
  display: block;
  width: 100%;
  height: 100%;
  cursor: grab;
  touch-action: none;
}

.xmas-canvas:active {
  cursor: grabbing;
}

.wish-banner {
  position: absolute;
  top: 24px;
  left: 50%;
  transform: translateX(-50%);
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 9px 18px;
  border-radius: var(--radius-pill);
  background: rgba(20, 20, 19, 0.88);
  border: 1px solid rgba(232, 198, 120, 0.55);
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.45);
  backdrop-filter: blur(10px);
  color: #f3cf7a;
  font-size: 14px;
  font-weight: 500;
  letter-spacing: 0.02em;
  pointer-events: none;
  z-index: 15;
  white-space: nowrap;
}

.wish-fade-enter-active,
.wish-fade-leave-active {
  transition: opacity 0.35s ease, transform 0.35s ease;
}

.wish-fade-enter-from,
.wish-fade-leave-to {
  opacity: 0;
  transform: translate(-50%, -8px);
}

.hud-container {
  position: absolute;
  top: 16px;
  right: 16px;
  width: 268px;
  border-radius: var(--radius-md);
  background: rgba(20, 20, 19, 0.86);
  border: 1px solid rgba(245, 243, 238, 0.14);
  box-shadow: 0 14px 36px rgba(0, 0, 0, 0.48);
  backdrop-filter: blur(12px);
  color: #f5f3ee;
  z-index: 20;
  overflow: hidden;
}

.hud-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 14px;
  border-bottom: 1px solid rgba(245, 243, 238, 0.1);
}

.hud-container.collapsed .hud-header {
  border-bottom: none;
}

.hud-title {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-size: 13px;
  font-weight: 600;
  color: #f5f3ee;
}

.hud-header-actions {
  display: flex;
  gap: 6px;
}

.icon-btn {
  width: 28px;
  height: 28px;
  border-radius: var(--radius-sm);
  border: 1px solid rgba(245, 243, 238, 0.14);
  background: rgba(245, 243, 238, 0.06);
  color: #d6d3cb;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--dur-fast) ease,
    border-color var(--dur-fast) ease,
    color var(--dur-fast) ease;
}

.icon-btn:hover,
.icon-btn.active {
  background: rgba(232, 198, 120, 0.2);
  border-color: rgba(232, 198, 120, 0.6);
  color: #f3cf7a;
}

.hud-body {
  padding: 12px 14px 14px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.section-label {
  font-family: var(--font-mono);
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: #9e9b93;
  margin-bottom: 6px;
}

.chip-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.chip-row {
  display: flex;
  gap: 6px;
}

.chip-btn {
  flex: 1;
  padding: 6px 8px;
  border-radius: var(--radius-sm);
  border: 1px solid rgba(245, 243, 238, 0.12);
  background: rgba(245, 243, 238, 0.04);
  color: #d6d3cb;
  font-size: 12px;
  cursor: pointer;
  transition: background-color var(--dur-fast) ease,
    border-color var(--dur-fast) ease,
    color var(--dur-fast) ease;
}

.chip-btn:hover {
  background: rgba(245, 243, 238, 0.1);
  color: #ffffff;
}

.chip-btn.active {
  background: #f5f3ee;
  border-color: #f5f3ee;
  color: #141413;
  font-weight: 600;
}

.action-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
}

.stage-action-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 8px 6px;
  border-radius: var(--radius-sm);
  border: 1px solid rgba(245, 243, 238, 0.18);
  background: rgba(245, 243, 238, 0.08);
  color: #f5f3ee;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color var(--dur-fast) ease, border-color var(--dur-fast) ease;
}

.stage-action-btn:hover {
  background: rgba(245, 243, 238, 0.16);
  border-color: rgba(245, 243, 238, 0.35);
}

.stage-action-btn--accent {
  background: var(--accent);
  border-color: var(--accent);
  color: #ffffff;
}

.stage-action-btn--accent:hover {
  background: var(--accent-hover);
  border-color: var(--accent-hover);
}

.wish-form {
  display: flex;
  gap: 6px;
}

.wish-input {
  flex: 1;
  min-width: 0;
  padding: 7px 10px;
  border-radius: var(--radius-sm);
  border: 1px solid rgba(245, 243, 238, 0.16);
  background: rgba(0, 0, 0, 0.35);
  color: #f5f3ee;
  font-size: 12px;
  outline: none;
}

.wish-input::placeholder {
  color: #8c8982;
}

.wish-input:focus {
  border-color: #f3cf7a;
}

.wish-submit {
  width: 34px;
  border-radius: var(--radius-sm);
  border: none;
  background: #f3cf7a;
  color: #141413;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: filter var(--dur-fast) ease;
}

.wish-submit:hover {
  filter: brightness(1.06);
}

.hint-pill {
  position: absolute;
  bottom: 14px;
  left: 50%;
  transform: translateX(-50%);
  padding: 6px 16px;
  border-radius: var(--radius-pill);
  background: rgba(20, 20, 19, 0.72);
  border: 1px solid rgba(245, 243, 238, 0.12);
  backdrop-filter: blur(8px);
  color: rgba(245, 243, 238, 0.8);
  font-size: 12px;
  pointer-events: none;
  white-space: nowrap;
  z-index: 10;
}

@media (max-width: 640px) {
  .hud-container {
    width: calc(100% - 32px);
    max-width: 280px;
  }

  .hint-pill {
    max-width: calc(100% - 24px);
    overflow: hidden;
    text-overflow: ellipsis;
  }
}
</style>
