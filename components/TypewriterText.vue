<script setup>
import { ref, onUnmounted } from 'vue'
import { onSlideEnter, onSlideLeave } from '@slidev/client'

const props = defineProps({
  text: { type: String, required: true },
  speed: { type: Number, default: 50 },
  delay: { type: Number, default: 0 },
  cursor: { type: Boolean, default: true },
})

const displayed = ref('')
const showCursor = ref(true)
const isComplete = ref(false)
let timer = null
let delayTimer = null

function startTyping() {
  displayed.value = ''
  isComplete.value = false
  showCursor.value = true
  let i = 0

  delayTimer = setTimeout(() => {
    timer = setInterval(() => {
      if (i < props.text.length) {
        displayed.value += props.text[i]
        i++
      } else {
        clearInterval(timer)
        timer = null
        isComplete.value = true
      }
    }, props.speed)
  }, props.delay)
}

function reset() {
  if (timer) { clearInterval(timer); timer = null }
  if (delayTimer) { clearTimeout(delayTimer); delayTimer = null }
  displayed.value = ''
  isComplete.value = false
}

onSlideEnter(() => {
  reset()
  startTyping()
})

onSlideLeave(() => {
  reset()
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
  if (delayTimer) clearTimeout(delayTimer)
})
</script>

<template>
  <span class="typewriter">
    <span>{{ displayed }}</span>
    <span v-if="cursor && showCursor" class="typewriter-cursor" :class="{ blink: isComplete }">|</span>
  </span>
</template>

<style scoped>
.typewriter {
  display: inline;
}
.typewriter-cursor {
  font-weight: 100;
  opacity: 0.8;
}
.typewriter-cursor.blink {
  animation: blink 1s step-end infinite;
}
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}
</style>
