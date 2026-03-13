<script setup>
import { ref, onUnmounted } from 'vue'
import { useNav } from '@slidev/client'
import { onSlideEnter, onSlideLeave } from '@slidev/client'

const props = defineProps({
  seconds: { type: Number, default: 5 },
  autoAdvance: { type: Boolean, default: false },
  message: { type: String, default: 'Start!' },
})

const { nextSlide } = useNav()

const count = ref(props.seconds)
const isFinished = ref(false)
const isPulsing = ref(false)
let timer = null

function startCountdown() {
  count.value = props.seconds
  isFinished.value = false

  timer = setInterval(() => {
    isPulsing.value = true
    setTimeout(() => { isPulsing.value = false }, 300)

    count.value--
    if (count.value <= 0) {
      clearInterval(timer)
      timer = null
      isFinished.value = true

      if (props.autoAdvance) {
        setTimeout(() => {
          nextSlide()
        }, 1500)
      }
    }
  }, 1000)
}

function reset() {
  if (timer) { clearInterval(timer); timer = null }
  count.value = props.seconds
  isFinished.value = false
  isPulsing.value = false
}

onSlideEnter(() => {
  reset()
  startCountdown()
})

onSlideLeave(() => {
  reset()
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="countdown-container">
    <div v-if="!isFinished" class="countdown-number" :class="{ pulse: isPulsing }">
      {{ count }}
    </div>
    <div v-else class="countdown-message">
      {{ message }}
    </div>
  </div>
</template>

<style scoped>
.countdown-container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 200px;
}
.countdown-number {
  font-size: 12rem;
  font-weight: bold;
  line-height: 1;
  opacity: 0.9;
  transition: transform 0.3s ease;
}
.countdown-number.pulse {
  transform: scale(1.2);
}
.countdown-message {
  font-size: 5rem;
  font-weight: bold;
  animation: fadeInUp 0.5s ease;
}
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
