<template>
  <div class="overlay">
    <div class="modal">
      <div class="display">
        {{ display || '0' }}
      </div>

      <div class="buttons">
        <button class="gray" @click="clear">AC</button>
        <button class="gray" @click="toggleSign">±</button>
        <button class="gray" @click="percent">%</button>
        <button class="orange" @click="setOp('÷')">÷</button>

        <button @click="input('7')">7</button>
        <button @click="input('8')">8</button>
        <button @click="input('9')">9</button>
        <button class="orange" @click="setOp('×')">×</button>

        <button @click="input('4')">4</button>
        <button @click="input('5')">5</button>
        <button @click="input('6')">6</button>
        <button class="orange" @click="setOp('-')">−</button>

        <button @click="input('1')">1</button>
        <button @click="input('2')">2</button>
        <button @click="input('3')">3</button>
        <button class="orange" @click="setOp('+')">+</button>

        <button class="zero" @click="input('0')">0</button>
        <button @click="input('.')">.</button>
        <button class="orange" @click="equal">=</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const display = ref('')
let first = null
let op = null
let reset = false

function input(num) {
  if (reset) {
    display.value = ''
    reset = false
  }
  if (num === '.' && display.value.includes('.')) return
  display.value += num
}

function clear() {
  display.value = ''
  first = null
  op = null
}

function setOp(operator) {
  if (!display.value) return
  first = parseFloat(display.value)
  op = operator
  reset = true
}

function equal() {
  if (!op || first === null) return

  const second = parseFloat(display.value)
  let result = 0

  switch (op) {
    case '+': result = first + second; break
    case '-': result = first - second; break
    case '×': result = first * second; break
    case '÷': result = second === 0 ? 'Error' : first / second; break
  }

  display.value = result.toString()
  first = null
  op = null
  reset = true
}

function toggleSign() {
  if (!display.value) return
  display.value = String(parseFloat(display.value) * -1)
}

function percent() {
  if (!display.value) return
  display.value = String(parseFloat(display.value) / 100)
}
</script>

<style scoped>
/* overlay background */
.overlay {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100dvh;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  justify-content: center;
  align-items: center;
}

/* modal box */
/* modal box */
.modal {
  width: min(380px, 92vw);
  max-height: 95dvh;
  background: #000;
  border-radius: 35px;
  padding: 20px;
  box-shadow: 0 20px 60px rgba(0,0,0,0.6);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

/* display */
.display {
  color: white;
  font-size: 64px;
  text-align: right;
  padding: 20px;
  min-height: 120px;
  word-break: break-all;
}

/* buttons */
.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

button {
  aspect-ratio: 1;
  border-radius: 50%;
  border: none;
  font-size: 22px;
  background: #333;
  color: white;
  cursor: pointer;
}

button:active {
  transform: scale(0.92);
}

.orange {
  background: #ff9f0a;
}

.gray {
  background: #a5a5a5;
  color: black;
}

.zero {
  grid-column: span 2;
  border-radius: 999px;
  aspect-ratio: auto;
}
</style>