<template>
  <div class="calc">
    <!-- Écran -->
    <div class="ecran">
      <span class="expression">{{ expression }}</span>
      <span class="resultat">{{ affichage }}</span>
    </div>

    <!-- Boutons -->
    <div class="boutons">
      <button class="btn large rouge" @click="reset">C</button>
      <button class="btn rouge" @click="supprimer">⌫</button>
      <button class="btn orange" @click="appuyer('%')">%</button>
      <button class="btn orange" @click="appuyer('/')">÷</button>

      <button class="btn" @click="appuyer('7')">7</button>
      <button class="btn" @click="appuyer('8')">8</button>
      <button class="btn" @click="appuyer('9')">9</button>
      <button class="btn orange" @click="appuyer('*')">×</button>

      <button class="btn" @click="appuyer('4')">4</button>
      <button class="btn" @click="appuyer('5')">5</button>
      <button class="btn" @click="appuyer('6')">6</button>
      <button class="btn orange" @click="appuyer('-')">−</button>

      <button class="btn" @click="appuyer('1')">1</button>
      <button class="btn" @click="appuyer('2')">2</button>
      <button class="btn" @click="appuyer('3')">3</button>
      <button class="btn orange" @click="appuyer('+')">+</button>

      <button class="btn large" @click="appuyer('0')">0</button>
      <button class="btn" @click="appuyer('.')">.</button>
      <button class="btn vert" @click="calculer">=</button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const affichage = ref('0')
const expression = ref('')

function appuyer(valeur) {
  if (affichage.value === '0' && valeur !== '.') {
    affichage.value = valeur
  } else {
    affichage.value += valeur
  }
}

function calculer() {
  try {
    expression.value = affichage.value + ' ='
    affichage.value = String(eval(affichage.value))
  } catch {
    affichage.value = 'Erreur'
  }
}

function reset() {
  affichage.value = '0'
  expression.value = ''
}

function supprimer() {
  if (affichage.value.length === 1) {
    affichage.value = '0'
  } else {
    affichage.value = affichage.value.slice(0, -1)
  }
}
</script>

<style scoped>
.calc {
  background: #1c1c1e;
  border-radius: 20px;
  padding: 20px;
  width: 320px;
  margin: 60px auto;
  box-shadow: 0 20px 60px rgba(0,0,0,0.4);
}

.ecran {
  text-align: right;
  padding: 10px 12px 20px;
  color: white;
}

.expression {
  display: block;
  font-size: 0.9rem;
  color: #888;
  min-height: 20px;
}

.resultat {
  display: block;
  font-size: 2.4rem;
  font-weight: 300;
  word-break: break-all;
}

.boutons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

.btn {
  background: #2c2c2e;
  color: white;
  border: none;
  border-radius: 50%;
  width: 68px;
  height: 68px;
  font-size: 1.3rem;
  cursor: pointer;
  transition: opacity 0.15s;
}

.btn:hover { opacity: 0.8; }
.btn:active { opacity: 0.5; }

.btn.large {
  grid-column: span 2;
  border-radius: 34px;
  width: 100%;
}

.btn.rouge  { background: #ff453a; }
.btn.orange { background: #ff9f0a; color: #fff; }
.btn.vert   { background: #30d158; color: #fff; }
</style>