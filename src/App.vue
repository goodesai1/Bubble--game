<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  min-height: 100vh;
  overflow: hidden;
}

#app {
  width: 100vw;
  height: 100vh;
  position: relative;
}

.game-container {
  width: 100%;
  height: 100%;
  position: relative;
}

.game-area {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}

.bubble {
  position: absolute;
  border-radius: 50%;
  cursor: pointer;
  transition: transform 0.1s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  color: white;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
  user-select: none;
}

.bubble:hover {
  transform: scale(1.1);
}

.bubble:active {
  transform: scale(0.95);
}

.shooter {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}

.next-bubble {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  position: relative;
}

.aim-line {
  position: absolute;
  bottom: 80px;
  left: 50%;
  width: 2px;
  height: 300px;
  background: linear-gradient(to top, rgba(255, 255, 255, 0.8), transparent);
  transform-origin: bottom center;
  pointer-events: none;
}

.score-board {
  position: absolute;
  top: 20px;
  left: 20px;
  background: rgba(0, 0, 0, 0.5);
  padding: 15px 25px;
  border-radius: 15px;
  color: white;
  font-size: 18px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.score-board h2 {
  font-size: 14px;
  opacity: 0.8;
  margin-bottom: 5px;
}

.score-board .score {
  font-size: 32px;
  font-weight: bold;
  color: #ffd700;
}

.game-over {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  z-index: 100;
}

.game-over h1 {
  font-size: 48px;
  margin-bottom: 20px;
  color: #ff6b6b;
}

.game-over .final-score {
  font-size: 24px;
  margin-bottom: 30px;
}

.game-over button {
  padding: 15px 40px;
  font-size: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.game-over button:hover {
  transform: scale(1.05);
  box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
}

.controls {
  position: absolute;
  bottom: 20px;
  right: 20px;
  display: flex;
  gap: 10px;
}

.controls button {
  padding: 10px 20px;
  font-size: 14px;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 20px;
  cursor: pointer;
  transition: background 0.2s;
}

.controls button:hover {
  background: rgba(255, 255, 255, 0.2);
}

.combo-text {
  position: absolute;
  font-size: 24px;
  font-weight: bold;
  color: #ffd700;
  pointer-events: none;
  animation: floatUp 1s ease-out forwards;
}

@keyframes floatUp {
  0% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
  100% {
    opacity: 0;
    transform: translateY(-50px) scale(1.5);
  }
}

.pop-animation {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
  animation: pop 0.3s ease-out forwards;
}

@keyframes pop {
  0% {
    transform: scale(1);
    opacity: 0.8;
  }
  100% {
    transform: scale(2);
    opacity: 0;
  }
}
</style>

<template>
  <div class="game-container">
    <div class="game-area" ref="gameArea" @click="handleShoot" @mousemove="updateAim">
      <div class="score-board">
        <h2>SCORE</h2>
        <div class="score">{{ score }}</div>
      </div>
      
      <div class="aim-line" :style="{ transform: `translateX(-50%) rotate(${angle}deg)` }"></div>
      
      <div
        v-for="bubble in bubbles"
        :key="bubble.id"
        class="bubble"
        :style="getBubbleStyle(bubble)"
        @click.stop="popBubble(bubble)"
      >
        {{ bubble.value }}
      </div>
      
      <div
        v-for="projectile in projectiles"
        :key="projectile.id"
        class="bubble"
        :style="getProjectileStyle(projectile)"
      ></div>
      
      <div
        v-for="pop in popEffects"
        :key="pop.id"
        class="pop-animation"
        :style="{
          left: pop.x + 'px',
          top: pop.y + 'px',
          width: pop.size + 'px',
          height: pop.size + 'px',
          background: pop.color
        }"
      ></div>
      
      <div
        v-for="combo in comboTexts"
        :key="combo.id"
        class="combo-text"
        :style="{ left: combo.x + 'px', top: combo.y + 'px' }"
      >
        {{ combo.text }}
      </div>
      
      <div class="shooter">
        <div
          class="next-bubble"
          :style="{ background: currentBubble.color }"
        ></div>
      </div>
      
      <div class="controls">
        <button @click="resetGame">New Game</button>
        <button @click="togglePause">{{ isPaused ? 'Resume' : 'Pause' }}</button>
      </div>
      
      <div v-if="gameOver" class="game-over">
        <h1>Game Over!</h1>
        <div class="final-score">Final Score: {{ score }}</div>
        <button @click="resetGame">Play Again</button>
      </div>
      
      <div v-if="isPaused && !gameOver" class="game-over">
        <h1>Paused</h1>
        <button @click="togglePause">Resume</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted, onUnmounted } from 'vue'

interface Bubble {
  id: number
  x: number
  y: number
  size: number
  color: string
  value: number
}

interface Projectile {
  id: number
  x: number
  y: number
  vx: number
  vy: number
  size: number
  color: string
}

interface PopEffect {
  id: number
  x: number
  y: number
  size: number
  color: string
}

interface ComboText {
  id: number
  x: number
  y: number
  text: string
}

const gameArea = ref<HTMLElement | null>(null)
const score = ref(0)
const angle = ref(0)
const gameOver = ref(false)
const isPaused = ref(false)

const bubbles = ref<Bubble[]>([])
const projectiles = ref<Projectile[]>([])
const popEffects = ref<PopEffect[]>([])
const comboTexts = ref<ComboText[]>([])

const currentBubble = reactive({
  color: '#ff6b6b'
})

const colors = ['#ff6b6b', '#4ecdc4', '#45b7d1', '#96ceb4', '#ffeaa7', '#dfe6e9', '#a29bfe', '#fd79a8']

let bubbleId = 0
let projectileId = 0
let popId = 0
let comboId = 0
let gameLoop: number | null = null
let lastTime = 0

const BUBBLE_SIZE = 40
const PROJECTILE_SPEED = 12
const GRAVITY = 0.15

function getRandomColor() {
  return colors[Math.floor(Math.random() * colors.length)]
}

function generateValue() {
  const rand = Math.random()
  if (rand < 0.4) return Math.floor(Math.random() * 5) + 1
  if (rand < 0.7) return Math.floor(Math.random() * 5) + 6
  return Math.floor(Math.random() * 5) + 11
}

function initBubbles() {
  bubbles.value = []
  const cols = 12
  const rows = 8
  
  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      const offset = row % 2 === 0 ? 0 : BUBBLE_SIZE / 2
      bubbles.value.push({
        id: bubbleId++,
        x: col * BUBBLE_SIZE + offset + 50,
        y: row * BUBBLE_SIZE * 0.85 + 50,
        size: BUBBLE_SIZE,
        color: getRandomColor(),
        value: generateValue()
      })
    }
  }
}

function updateAim(e: MouseEvent) {
  if (!gameArea.value) return
  const rect = gameArea.value.getBoundingClientRect()
  const shooterX = rect.width / 2
  const shooterY = rect.height - 70
  const dx = e.clientX - rect.left - shooterX
  const dy = e.clientY - rect.top - shooterY
  angle.value = Math.atan2(dy, dx) * (180 / Math.PI) - 90
}

function handleShoot(e: MouseEvent) {
  if (gameOver.value || isPaused.value) return
  
  const angleRad = (angle.value + 90) * (Math.PI / 180)
  const shooterX = (gameArea.value?.clientWidth || 800) / 2
  const shooterY = (gameArea.value?.clientHeight || 600) - 70
  
  projectiles.value.push({
    id: projectileId++,
    x: shooterX,
    y: shooterY,
    vx: Math.cos(angleRad) * PROJECTILE_SPEED,
    vy: Math.sin(angleRad) * PROJECTILE_SPEED,
    size: BUBBLE_SIZE,
    color: currentBubble.color
  })
  
  currentBubble.color = getRandomColor()
}

function popBubble(bubble: Bubble) {
  if (gameOver.value || isPaused.value) return
  
  score.value += bubble.value * 10
  
  popEffects.value.push({
    id: popId++,
    x: bubble.x,
    y: bubble.y,
    size: bubble.size,
    color: bubble.color
  })
  
  setTimeout(() => {
    popEffects.value = popEffects.value.filter(p => p.id !== (popId - 1))
  }, 300)
  
  bubbles.value = bubbles.value.filter(b => b.id !== bubble.id)
  
  if (bubbles.value.length === 0) {
    gameOver.value = true
  }
}

function getBubbleStyle(bubble: Bubble) {
  return {
    left: bubble.x + 'px',
    top: bubble.y + 'px',
    width: bubble.size + 'px',
    height: bubble.size + 'px',
    background: `radial-gradient(circle at 30% 30%, ${bubble.color}, ${darkenColor(bubble.color, 30)})`,
    boxShadow: `inset -5px -5px 10px rgba(0,0,0,0.3), 0 5px 15px rgba(0,0,0,0.2)`
  }
}

function getProjectileStyle(projectile: Projectile) {
  return {
    left: projectile.x + 'px',
    top: projectile.y + 'px',
    width: projectile.size + 'px',
    height: projectile.size + 'px',
    background: `radial-gradient(circle at 30% 30%, ${projectile.color}, ${darkenColor(projectile.color, 30)})`,
    boxShadow: `inset -5px -5px 10px rgba(0,0,0,0.3)`
  }
}

function darkenColor(color: string, amount: number) {
  const hex = color.replace('#', '')
  const r = Math.max(0, parseInt(hex.substring(0, 2), 16) - amount)
  const g = Math.max(0, parseInt(hex.substring(2, 4), 16) - amount)
  const b = Math.max(0, parseInt(hex.substring(4, 6), 16) - amount)
  return `#${r.toString(16).padStart(2, '0')}${g.toString(16).padStart(2, '0')}${b.toString(16).padStart(2, '0')}`
}

function update(timestamp: number) {
  if (!lastTime) lastTime = timestamp
  const delta = timestamp - lastTime
  lastTime = timestamp
  
  if (!isPaused.value && !gameOver.value) {
    for (let i = projectiles.value.length - 1; i >= 0; i--) {
      const p = projectiles.value[i]
      p.x += p.vx
      p.y += p.vy
      p.vy += GRAVITY
      
      const width = gameArea.value?.clientWidth || 800
      const height = gameArea.value?.clientHeight || 600
      
      if (p.x < 0 || p.x > width - p.size) {
        p.vx *= -0.8
        p.x = Math.max(0, Math.min(p.x, width - p.size))
      }
      
      if (p.y > height) {
        projectiles.value.splice(i, 1)
        continue
      }
      
      for (let j = bubbles.value.length - 1; j >= 0; j--) {
        const b = bubbles.value[j]
        const dx = p.x - b.x
        const dy = p.y - b.y
        const distance = Math.sqrt(dx * dx + dy * dy)
        
        if (distance < (p.size + b.size) / 2) {
          score.value += b.value * 10
          
          popEffects.value.push({
            id: popId++,
            x: b.x,
            y: b.y,
            size: b.size,
            color: b.color
          })
          
          setTimeout(() => {
            popEffects.value = popEffects.value.filter(eff => eff.id !== (popId - 1))
          }, 300)
          
          bubbles.value.splice(j, 1)
          projectiles.value.splice(i, 1)
          
          if (bubbles.value.length === 0) {
            gameOver.value = true
          }
          break
        }
      }
    }
    
    let lowestY = 0
    bubbles.value.forEach(b => {
      if (b.y + b.size > lowestY) {
        lowestY = b.y + b.size
      }
    })
    
    if (lowestY > (gameArea.value?.clientHeight || 600) - 100) {
      gameOver.value = true
    }
  }
  
  gameLoop = requestAnimationFrame(update)
}

function resetGame() {
  score.value = 0
  gameOver.value = false
  isPaused.value = false
  projectiles.value = []
  popEffects.value = []
  comboTexts.value = []
  currentBubble.color = getRandomColor()
  initBubbles()
}

function togglePause() {
  isPaused.value = !isPaused.value
}

onMounted(() => {
  initBubbles()
  gameLoop = requestAnimationFrame(update)
})

onUnmounted(() => {
  if (gameLoop) {
    cancelAnimationFrame(gameLoop)
  }
})
</script>