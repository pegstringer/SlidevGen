<script setup>
import { useNav } from '@slidev/client'
import { ref, onUnmounted, computed, watch } from 'vue'

const props = defineProps({
  interval: { type: Number, default: 5000 },
})

const { next, hasNext, currentSlideNo, total } = useNav()

const state = ref('idle') // 'idle' | 'playing' | 'paused'
const progress = ref(0)
const currentInterval = ref(props.interval)
const showSettings = ref(false)
let timer = null
let progressTimer = null

const PROGRESS_STEP = 50 // ms
const intervalSec = computed(() => (currentInterval.value / 1000).toFixed(1).replace(/\.0$/, ''))

function startProgress() {
  progress.value = 0
  progressTimer = setInterval(() => {
    progress.value = Math.min(progress.value + (PROGRESS_STEP / currentInterval.value) * 100, 100)
  }, PROGRESS_STEP)
}

function stopProgress() {
  if (progressTimer) {
    clearInterval(progressTimer)
    progressTimer = null
  }
  progress.value = 0
}

async function advance() {
  if (!hasNext.value) {
    stop()
    return
  }
  await next()
  progress.value = 0
}

function play() {
  state.value = 'playing'
  startProgress()
  timer = setInterval(() => {
    advance()
    progress.value = 0
  }, currentInterval.value)
}

function pause() {
  state.value = 'paused'
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  stopProgress()
}

function stop() {
  state.value = 'idle'
  if (timer) {
    clearInterval(timer)
    timer = null
  }
  stopProgress()
}

function toggle() {
  if (state.value === 'idle') play()
  else if (state.value === 'playing') pause()
  else play()
}

function adjustInterval(delta) {
  const newVal = currentInterval.value + delta
  if (newVal >= 1000 && newVal <= 30000) {
    currentInterval.value = newVal
    // 再生中ならタイマーを再起動して新しい間隔を適用
    if (state.value === 'playing') {
      if (timer) clearInterval(timer)
      stopProgress()
      startProgress()
      timer = setInterval(() => {
        advance()
        progress.value = 0
      }, currentInterval.value)
    }
  }
}

function toggleSettings() {
  showSettings.value = !showSettings.value
}

onUnmounted(() => {
  if (timer) clearInterval(timer)
  if (progressTimer) clearInterval(progressTimer)
})

const buttonLabel = computed(() => {
  if (state.value === 'playing') return 'pause'
  if (state.value === 'paused') return 'play'
  return 'play'
})
</script>

<template>
  <div class="autoplay-container">
    <div class="autoplay-progress" :style="{ width: progress + '%' }" />
    <div class="autoplay-controls">
      <button class="autoplay-btn" @click="toggle" :title="buttonLabel">
        <!-- Play icon -->
        <svg v-if="state !== 'playing'" viewBox="0 0 24 24" width="20" height="20" fill="currentColor">
          <path d="M8 5v14l11-7z"/>
        </svg>
        <!-- Pause icon -->
        <svg v-else viewBox="0 0 24 24" width="20" height="20" fill="currentColor">
          <path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>
        </svg>
      </button>
      <button v-if="state !== 'idle'" class="autoplay-btn" @click="stop" title="stop">
        <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor">
          <path d="M6 6h12v12H6z"/>
        </svg>
      </button>
      <button class="autoplay-btn interval-badge" @click="toggleSettings" title="間隔設定">
        {{ intervalSec }}s
      </button>
      <span class="autoplay-label">
        {{ currentSlideNo }} / {{ total }}
      </span>
    </div>
    <!-- 間隔設定パネル -->
    <div v-if="showSettings" class="interval-panel">
      <button class="interval-btn" @click="adjustInterval(-1000)" :disabled="currentInterval <= 1000">−</button>
      <span class="interval-display">{{ intervalSec }}秒</span>
      <button class="interval-btn" @click="adjustInterval(1000)" :disabled="currentInterval >= 30000">+</button>
    </div>
  </div>
</template>

<style scoped>
.autoplay-container {
  position: fixed;
  bottom: 60px;
  right: 20px;
  z-index: 100;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(8px);
  border-radius: 12px;
  padding: 8px 12px;
  overflow: hidden;
  min-width: 120px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}
.autoplay-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  height: 3px;
  background: #4ade80;
  transition: width 50ms linear;
  border-radius: 0 0 12px 12px;
}
.autoplay-controls {
  display: flex;
  align-items: center;
  gap: 8px;
}
.autoplay-btn {
  background: none;
  border: none;
  color: #333;
  cursor: pointer;
  padding: 4px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}
.autoplay-btn:hover {
  background: rgba(0, 0, 0, 0.1);
}
.interval-badge {
  font-size: 11px;
  font-family: monospace;
  padding: 2px 6px;
  border-radius: 8px;
  background: rgba(0, 0, 0, 0.08);
}
.interval-badge:hover {
  background: rgba(0, 0, 0, 0.15);
}
.autoplay-label {
  color: rgba(0, 0, 0, 0.6);
  font-size: 12px;
  font-family: monospace;
}
.interval-panel {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 6px;
  padding-top: 6px;
  border-top: 1px solid rgba(0, 0, 0, 0.1);
}
.interval-btn {
  background: rgba(0, 0, 0, 0.08);
  border: none;
  color: #333;
  cursor: pointer;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: bold;
  transition: background 0.2s;
}
.interval-btn:hover:not(:disabled) {
  background: rgba(0, 0, 0, 0.18);
}
.interval-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}
.interval-display {
  font-size: 12px;
  font-family: monospace;
  min-width: 32px;
  text-align: center;
}

:global(.dark) .autoplay-container {
  background: rgba(255, 255, 255, 0.15);
  box-shadow: 0 2px 8px rgba(0,0,0,0.3);
}
:global(.dark) .autoplay-btn {
  color: white;
}
:global(.dark) .autoplay-btn:hover {
  background: rgba(255, 255, 255, 0.15);
}
:global(.dark) .interval-badge {
  background: rgba(255, 255, 255, 0.1);
}
:global(.dark) .interval-badge:hover {
  background: rgba(255, 255, 255, 0.2);
}
:global(.dark) .autoplay-label {
  color: rgba(255, 255, 255, 0.7);
}
:global(.dark) .interval-panel {
  border-top-color: rgba(255, 255, 255, 0.15);
}
:global(.dark) .interval-btn {
  background: rgba(255, 255, 255, 0.1);
  color: white;
}
:global(.dark) .interval-btn:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.2);
}
:global(.dark) .interval-display {
  color: rgba(255, 255, 255, 0.8);
}
</style>
