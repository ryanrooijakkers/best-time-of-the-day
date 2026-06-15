<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const now = ref(new Date())
let timer: ReturnType<typeof setInterval>

onMounted(() => {
  timer = setInterval(() => {
    now.value = new Date()
  }, 1000)
})

onUnmounted(() => {
  clearInterval(timer)
})

function getDutchTime(date: Date): Date {
  // Convert to Europe/Amsterdam time
  const dutchStr = date.toLocaleString('en-US', { timeZone: 'Europe/Amsterdam' })
  return new Date(dutchStr)
}

function getTargetTime(hours: number, minutes: number): Date {
  const dutch = getDutchTime(now.value)
  const target = new Date(dutch)
  target.setHours(hours, minutes, 0, 0)
  return target
}

type Phase = 'before-lunch' | 'lunch' | 'after-lunch' | 'after-work'

const currentPhase = computed<Phase>(() => {
  const dutch = getDutchTime(now.value)
  const h = dutch.getHours()
  const m = dutch.getMinutes()
  const totalMinutes = h * 60 + m

  if (totalMinutes < 720) return 'before-lunch'       // before 12:00
  if (totalMinutes < 750) return 'lunch'               // 12:00 - 12:29
  if (totalMinutes < 990) return 'after-lunch'         // 12:30 - 16:29
  return 'after-work'                                   // 16:30+
})

const countdown = computed(() => {
  const dutch = getDutchTime(now.value)

  let targetH: number
  let targetM: number

  if (currentPhase.value === 'before-lunch') {
    targetH = 12
    targetM = 0
  } else if (currentPhase.value === 'after-lunch') {
    targetH = 16
    targetM = 30
  } else {
    return { hours: 0, minutes: 0, seconds: 0 }
  }

  const target = getTargetTime(targetH, targetM)
  const diff = Math.max(0, target.getTime() - dutch.getTime())

  const totalSeconds = Math.floor(diff / 1000)
  const hours = Math.floor(totalSeconds / 3600)
  const minutes = Math.floor((totalSeconds % 3600) / 60)
  const seconds = totalSeconds % 60

  return { hours, minutes, seconds }
})

const title = computed(() => {
  switch (currentPhase.value) {
    case 'before-lunch':
      return 'The second best time of the day'
    case 'lunch':
      return 'Eet smakelijk! 🍽️'
    case 'after-lunch':
      return 'The best time of the day'
    case 'after-work':
      return '🎉 Time to go home! 🎉'
  }
})

const subtitle = computed(() => {
  switch (currentPhase.value) {
    case 'before-lunch':
      return 'Lunch at 12:00'
    case 'lunch':
      return 'Enjoy your lunch break!'
    case 'after-lunch':
      return 'Going home at 16:30'
    case 'after-work':
      return 'The best time is NOW!'
  }
})

const emoji = computed(() => {
  switch (currentPhase.value) {
    case 'before-lunch':
      return '🍽️'
    case 'lunch':
      return '😋'
    case 'after-lunch':
      return '🏠'
    case 'after-work':
      return '🥳'
  }
})

function pad(n: number): string {
  return n.toString().padStart(2, '0')
}
</script>

<template>
  <section id="center">
    <div class="emoji-hero">{{ emoji }}</div>
    <div>
      <h1>{{ title }}</h1>
      <p class="subtitle">{{ subtitle }}</p>
    </div>
    <div v-if="currentPhase === 'before-lunch' || currentPhase === 'after-lunch'" class="timer">
      <div class="timer-segment">
        <span class="timer-value">{{ pad(countdown.hours) }}</span>
        <span class="timer-label">hours</span>
      </div>
      <span class="timer-colon">:</span>
      <div class="timer-segment">
        <span class="timer-value">{{ pad(countdown.minutes) }}</span>
        <span class="timer-label">minutes</span>
      </div>
      <span class="timer-colon">:</span>
      <div class="timer-segment">
        <span class="timer-value">{{ pad(countdown.seconds) }}</span>
        <span class="timer-label">seconds</span>
      </div>
    </div>
    <div v-else class="celebration">
      <p class="celebration-text">
        {{ currentPhase === 'lunch' ? '🥪🍜🥗🍕' : '🚗💨' }}
      </p>
    </div>
  </section>
</template>

<style scoped>
.emoji-hero {
  font-size: 80px;
  line-height: 1;
  margin-bottom: 8px;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.subtitle {
  font-size: 20px;
  color: var(--text);
  margin-top: 8px;
}

.timer {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-top: 16px;
}

.timer-segment {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.timer-value {
  font-family: var(--mono);
  font-size: 72px;
  font-weight: 600;
  color: var(--accent);
  line-height: 1;
  letter-spacing: -2px;

  @media (max-width: 1024px) {
    font-size: 48px;
  }
}

.timer-label {
  font-size: 13px;
  text-transform: uppercase;
  letter-spacing: 2px;
  color: var(--text);
  margin-top: 8px;
}

.timer-colon {
  font-family: var(--mono);
  font-size: 56px;
  font-weight: 600;
  color: var(--accent);
  line-height: 1;
  margin-bottom: 20px;
  @media (max-width: 1024px) {
    font-size: 36px;
  }
}


.celebration {
  margin-top: 16px;
}

.celebration-text {
  font-size: 48px;
  letter-spacing: 8px;
}
</style>

