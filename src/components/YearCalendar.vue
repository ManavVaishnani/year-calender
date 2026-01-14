<template>
  <div class="calendar-container">
    <!-- Header -->
    <header class="header">
      <div class="date-display">
        <span class="day-name">{{ currentDayName }}</span>
        <span class="date-text">{{ formattedDate }}</span>
      </div>
      <div class="time-display">
        {{ formattedTime }}
      </div>
    </header>

    <!-- Year Progress Title -->
    <div class="year-title">
      <h1>{{ currentYear }}</h1>
      <p class="subtitle">Year Progress Tracker</p>
    </div>

    <!-- Dots Grid -->
    <div class="dots-container">
      <div class="dots-grid">
        <div
          v-for="day in totalDays"
          :key="day"
          class="dot"
          :class="{
            'dot-passed': day < daysPassed,
            'dot-today': day === daysPassed,
            'dot-future': day > daysPassed
          }"
          :style="{ animationDelay: `${day * 2}ms` }"
          :title="getDayTooltip(day)"
        ></div>
      </div>
    </div>

    <!-- Stats Section -->
    <div class="stats-section">
      
      <div class="stats-row">
        <div class="stat-item">
          <span class="stat-value passed">{{ daysPassed }}</span>
          <span class="stat-label">days passed</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-value remaining">{{ daysRemaining }}</span>
          <span class="stat-label">days left</span>
        </div>
        <div class="stat-divider"></div>
        <div class="stat-item">
          <span class="stat-value percentage">{{ percentageComplete.toFixed(1) }}%</span>
          <span class="stat-label">complete</span>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
      <p>{{ motivationalMessage }}</p>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Current time (updated every second)
const currentTime = ref(new Date())
let timeInterval = null

onMounted(() => {
  timeInterval = setInterval(() => {
    currentTime.value = new Date()
  }, 1000)
})

onUnmounted(() => {
  if (timeInterval) {
    clearInterval(timeInterval)
  }
})

// Date calculations
const currentYear = computed(() => currentTime.value.getFullYear())

const isLeapYear = computed(() => {
  const year = currentYear.value
  return (year % 4 === 0 && year % 100 !== 0) || (year % 400 === 0)
})

const totalDays = computed(() => isLeapYear.value ? 366 : 365)

const dayOfYear = computed(() => {
  const now = currentTime.value
  const start = new Date(now.getFullYear(), 0, 0)
  const diff = now - start
  const oneDay = 1000 * 60 * 60 * 24
  return Math.floor(diff / oneDay)
})

const daysPassed = computed(() => dayOfYear.value)
const daysRemaining = computed(() => totalDays.value - daysPassed.value)
const percentageComplete = computed(() => (daysPassed.value / totalDays.value) * 100)

// Formatted displays
const currentDayName = computed(() => {
  return currentTime.value.toLocaleDateString('en-US', { weekday: 'long' })
})

const formattedDate = computed(() => {
  return currentTime.value.toLocaleDateString('en-US', { 
    month: 'long', 
    day: 'numeric' 
  })
})

const formattedTime = computed(() => {
  return currentTime.value.toLocaleTimeString('en-US', { 
    hour: '2-digit', 
    minute: '2-digit',
    hour12: true 
  })
})

// Tooltip for each day
const getDayTooltip = (dayNumber) => {
  const date = new Date(currentYear.value, 0, dayNumber)
  return date.toLocaleDateString('en-US', { 
    weekday: 'short',
    month: 'short', 
    day: 'numeric' 
  })
}

// Motivational messages based on progress
const motivationalMessage = computed(() => {
  const pct = percentageComplete.value
  if (pct < 10) return "🚀 A new year begins! Make it count."
  if (pct < 25) return "🌱 The year is young. Plant your seeds."
  if (pct < 50) return "⚡ You're gaining momentum. Keep going!"
  if (pct < 75) return "🔥 Over halfway there. Stay focused!"
  if (pct < 90) return "🎯 The finish line is in sight!"
  return "🏆 The year is almost complete. Celebrate your journey!"
})
</script>

<style scoped>
.calendar-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: var(--spacing-lg);
  background: linear-gradient(180deg, var(--bg-primary) 0%, #0d0d0d 100%);
}

/* Header Styles */
.header {
  width: 100%;
  max-width: 600px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-md) 0;
  margin-bottom: var(--spacing-lg);
  animation: fadeIn 0.5s ease;
}

.date-display {
  display: flex;
  flex-direction: column;
}

.day-name {
  font-size: var(--font-size-lg);
  font-weight: 600;
  color: var(--text-primary);
}

.date-text {
  font-size: var(--font-size-sm);
  color: var(--text-secondary);
}

.time-display {
  font-size: var(--font-size-2xl);
  font-weight: 300;
  color: var(--text-secondary);
  font-variant-numeric: tabular-nums;
}

/* Year Title */
.year-title {
  text-align: center;
  margin-bottom: var(--spacing-xl);
  animation: fadeIn 0.6s ease;
}

.year-title h1 {
  font-size: var(--font-size-huge);
  font-weight: 700;
  background: linear-gradient(135deg, var(--text-primary) 0%, var(--text-secondary) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
  margin-bottom: var(--spacing-xs);
}

.subtitle {
  font-size: var(--font-size-sm);
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 2px;
}

/* Dots Container */
.dots-container {
  width: 100%;
  max-width: 600px;
  padding: var(--spacing-lg);
  background: var(--bg-card);
  border-radius: var(--border-radius);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.3);
  margin-bottom: var(--spacing-xl);
  animation: fadeIn 0.7s ease;
}

.dots-grid {
  display: grid;
  grid-template-columns: repeat(20, 1fr);
  gap: 6px;
  justify-items: center;
}

/* Dot Styles */
.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  transition: all var(--transition-base);
  animation: dotAppear 0.3s ease forwards;
  opacity: 0;
}

.dot-passed {
  background: var(--accent-orange);
  box-shadow: 0 0 6px var(--accent-orange-glow);
}

.dot-today {
  background: var(--dot-future);
}

.dot-future {
  background: var(--dot-future);
}

.dot:hover {
  transform: scale(1.5);
  cursor: pointer;
}

.dot-passed:hover {
  box-shadow: 0 0 15px var(--accent-orange-glow);
}

/* Stats Section */
.stats-section {
  width: 100%;
  max-width: 600px;
  animation: fadeIn 0.8s ease;
}



.stats-row {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: var(--spacing-lg);
  background: var(--bg-card);
  border-radius: var(--border-radius);
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.stat-value {
  font-size: var(--font-size-2xl);
  font-weight: 700;
  margin-bottom: var(--spacing-xs);
}

.stat-value.passed {
  color: var(--accent-orange);
}

.stat-value.remaining {
  color: var(--text-primary);
}

.stat-value.percentage {
  background: linear-gradient(135deg, var(--accent-orange) 0%, #ff8c5a 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.stat-label {
  font-size: var(--font-size-sm);
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 1px;
}

.stat-divider {
  width: 1px;
  height: 40px;
  background: var(--text-muted);
  opacity: 0.3;
}

/* Footer */
.footer {
  margin-top: var(--spacing-xl);
  text-align: center;
  animation: fadeIn 1s ease;
}

.footer p {
  font-size: var(--font-size-base);
  color: var(--text-secondary);
  font-style: italic;
}

/* Responsive Design */
@media (max-width: 640px) {
  .calendar-container {
    padding: var(--spacing-md);
  }

  .dots-grid {
    grid-template-columns: repeat(15, 1fr);
    gap: 5px;
  }

  .dot {
    width: 8px;
    height: 8px;
  }

  .year-title h1 {
    font-size: var(--font-size-3xl);
  }

  .time-display {
    font-size: var(--font-size-xl);
  }

  .stats-row {
    flex-direction: column;
    gap: var(--spacing-md);
  }

  .stat-divider {
    width: 60px;
    height: 1px;
  }
}

@media (max-width: 400px) {
  .dots-grid {
    grid-template-columns: repeat(12, 1fr);
    gap: 4px;
  }

  .dot {
    width: 7px;
    height: 7px;
  }
}
</style>
