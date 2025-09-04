<script setup>
import { ref } from 'vue'

// Estado del juego
const gameOver = ref(false)

const healCount = ref(0)                  // contador curación del jugador
const specialAttackCount = ref(0)         // contador ataque especial del jugador
const monsterSpecialAttackCount = ref(0)  // contador ataque especial del jugador
const monsterHealCount = ref(0)           // contador curación del monstruo

// Vida al inicio del juego
const playerHealth = ref(100)
const monsterHealth = ref(100)

const logs = ref([]) // array para los mensajes de accion

// Agregar el mensaje a la seccion de logs
const addLog = (message) => {
  logs.value.unshift(message)
}

// Probabilidad de acertar un ataque
const hitSuccess = (prob = 0.8) => {
  return Math.random() < prob
}

// Reiniciar juego
const resetGame = () => {
  playerHealth.value = 100
  monsterHealth.value = 100
  healCount.value = 0
  specialAttackCount.value = 0
  monsterHealCount.value = 0
  monsterSpecialAttackCount.value = 0
  logs.value = []
  gameOver.value = false
  addLog("🔄 Nueva partida iniciada")
}

// Revisa si el juego ya terminó
const checkEndGame = () => {
  if (monsterHealth.value <= 0) {
    monsterHealth.value = 0
    alert('FELICIDADES! TU GANASTE 🎉')
    resetGame()
    return true
  }
  if (playerHealth.value <= 0) {
    playerHealth.value = 0
    alert('TE MATÓ LA PIZZA 💀')
    resetGame()
    return true
  }
  return false
}

// ATAQUES DEL JUGADOR
const attackMonster = () => {
  if (gameOver.value) return
  if (playerHealth.value <= 0) return

  if (monsterHealth.value > 0) {
    if (hitSuccess(0.8)) {
      monsterHealth.value -= 10
      if (monsterHealth.value < 0) monsterHealth.value = 0
      addLog("Ataque exitoso ⚔️. El monstruo recibió -10 puntos de daño.")
    } else {
      addLog("Fallaste tu ataque 🥲. No le hiciste daño al monstruo.")
    }
  }

  // revisar si uno de los dos personajes fue derrotado
  if (checkEndGame()) {
    return
  }

  if (!gameOver.value) {
    monsterTurn()
  }
}

const specialAttackMonster = () => {
  if (gameOver.value) return
  if (playerHealth.value <= 0) return

  // Limita a 2 los ataques especiales
  if (specialAttackCount.value >= 2) {
    addLog("❌ No puedes usar más ataques especiales esta partida.")
    return
  }

  if (monsterHealth.value > 0) {
    if (hitSuccess(0.5)) {
      monsterHealth.value -= 20
      if (monsterHealth.value < 0) monsterHealth.value = 0
      addLog("¡Uy! Ese fue un gran golpe 💥. El monstruo recibió -20 puntos de daño.")
    } else {
      addLog("Fallaste tu ataque especial 🥲. No le hiciste daño al monstruo.")
    }
    specialAttackCount.value++
  }

  if (checkEndGame()) {
    return
  }

  if (!gameOver.value) {
    monsterTurn()
  }
}

const recoverHealth = () => {
  if (gameOver.value) return
  if (playerHealth.value <= 0) return

  // Limita las curaciones a solo 1
  if (healCount.value >= 1) {
    addLog("❌ Solo puedes curarte una vez por partida.")
    return
  }

  // Evita curar si ya tienes 100 de vida
  if (playerHealth.value >= 100) {
    addLog("❌ No puedes curarte, ya tienes la vida al máximo. 💚")
    return
  }

  playerHealth.value += 20
  if (playerHealth.value > 100) playerHealth.value = 100
  addLog("💚 Te curaste 20 puntos de vida.")
  healCount.value++

  if (checkEndGame()) {
    return
  }

  monsterTurn()
}

// ATAQUES DEL MONSTRUO
const monsterTurn = () => {
  if (gameOver.value) return
  
  const action = Math.random() < 0.5 ? 'attack' : 'special'

  // Curación solo 1 vez, y solo si está bajo de vida
  if (monsterHealth.value < 50 && monsterHealCount.value < 1 && Math.random() < 0.3) {
    monsterHealth.value += 20
    if (monsterHealth.value > 100) monsterHealth.value = 100
    addLog("💚 El monstruo se curó 20 puntos de vida.")
    monsterHealCount.value++
    if (checkEndGame()) return
    return
  }

  if (action === 'attack') {
    if (hitSuccess(0.8)) {
      playerHealth.value -= 10
      if (playerHealth.value < 0) playerHealth.value = 0
      addLog("El monstruo atacó ⚔️. Recibiste -10 puntos de daño.")
    } else {
      addLog("El monstruo falló su ataque 😅. No recibiste daño.")
    }
  } else {
    if (monsterSpecialAttackCount.value >= 3) {
      addLog("❌ El monstruo ya no puede usar más ataques especiales.") 
      return
    }

    if (hitSuccess(0.8)) {
      playerHealth.value -= 20
      if (playerHealth.value < 0) playerHealth.value = 0
      addLog("¡El monstruo usó su ataque especial 💥! Recibiste -20 puntos de daño.")
      monsterSpecialAttackCount.value++
    } else {
      addLog("El monstruo falló su ataque especial 😅. No recibiste daño.")
      monsterSpecialAttackCount.value++
    }
  }

  if (checkEndGame()) return
}
</script>

<template>
  <header>
    <h1 class="p-8 bg-blue-300 text-center text-3xl">Monster Duel</h1>
  </header>
  <main>
    <!--seccion de cards para vida-->
    <section class="p-4 space-y-2 flex">

      <div class="flex h-[20%] w-[60%]">
        <div class="border p-3 flex-col rounded-md shadow-2xs w-[50%] h-[20%] m-2 bg-blue-200">
          <h1 class="font-bold text-center">Jugador ❤️</h1>
          <div class="p-4 mt-2 mb-2 border rounded-2xl bg-green-300 text-center transition-all duration-500 ease-out":style="{ width: playerHealth + '%' }">{{ playerHealth }}/100</div>
          <div class="grid place-items-center mt-[5%]">
            <img src="C:\Code\vuejs\hola-mundo\public\images\player.png" class="w-[35%] h-[100%]" alt=""></img>
          </div>
        </div>

        <div class="border p-3 flex-col rounded-md shadow-2xs w-[50%] h-[20%] m-2 bg-blue-200">
          <h1 class="font-bold text-center">monstruo 😈</h1>
          <div class="p-4 mt-2 mb-2 border rounded-2xl bg-green-300 text-center transition-all duration-500 ease-out":style="{ width: monsterHealth + '%' }">{{ monsterHealth }}/100</div>
          <div class="grid place-items-center">
            <img src="C:\Code\vuejs\hola-mundo\public\images\pizza.png" class="w-[37%] h-[100%]" alt="">
          </div>
        </div>
      </div>

      <!--seccion del log para datos-->
      <div class="flex flex-col w-[50%] border p-4 m-1 rounded-md overflow-y-auto max-h-64 bg-blue-200">
        <h1 class="font-bold mb-2">Acciones:</h1>
        <ul class="space-y-1 text-sm">
          <li v-for="(log, index) in logs" :key="index" class="p-2 rounded">
            {{ log }}
          </li>
        </ul>
      </div>

    </section>

    <!--seccion de controles-->
    <section>
      <h1 class="mt-[-1.5%] ml-[2%] font-bold">controles:</h1>
      <div class="rounded-md border w-[96%] m-3 ml-[2%] bg-blue-200">
        <button @click="attackMonster()" class="bg-blue-300 rounded-2xl border p-4 w-[30%] m-2 text-center ml-[4%]">Golpe</button>
        <button @click="specialAttackMonster()" class="bg-blue-300 rounded-2xl border p-4 w-[30%] m-2 text-center">Especial ({{specialAttackCount}}) de 2</button>
        <button @click="recoverHealth()" class="bg-blue-300 rounded-2xl border p-4 w-[30%] m-2 text-center">Curarse ({{ healCount }}) de 1</button>
        <button @click="resetGame()" class="bg-red-300 rounded-2xl border p-4 w-[30%] m-2 text-center ml-[35.2%]">Reiniciar</button>
      </div>
    </section>

  </main>
</template>