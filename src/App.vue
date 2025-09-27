<template>
  <div id="app">
    <!-- Экран ввода имени и возраста -->
    <NameInputScreen 
      v-if="currentScreen === 'name'"
      v-model:player-name="playerName"
      v-model:selected-age="selectedAge"
      @next="nextScreen"
    />

    <!-- Экран обучения -->
    <TutorialScreen 
      v-if="currentScreen === 'tutorial'"
      :player-name="playerName"
      v-model:tutorial-step="tutorialStep"
      @start-game="startGame"
    />
    
    <!-- Анимация листьев на экране туториала -->
    <div v-if="currentScreen === 'tutorial' && showLeafTransition" class="leaf-transition">
      <div class="leaf-left">
        <img src="/assets/costumes/leaf.png" alt="Лист" class="leaf-image">
      </div>
      <div class="leaf-right">
        <img src="/assets/costumes/leaf.png" alt="Лист" class="leaf-image">
      </div>
    </div>

    <!-- Игровой экран -->
    <div v-if="currentScreen === 'game'" class="game-container">
      <!-- Анимация листьев при переходе к игре -->
      <div v-if="showLeafTransition" class="leaf-transition">
        <div class="leaf-left">
          <img src="/assets/costumes/leaf.png" alt="Лист" class="leaf-image">
        </div>
        <div class="leaf-right">
          <img src="/assets/costumes/leaf.png" alt="Лист" class="leaf-image">
        </div>
      </div>
      
      <P5Game 
        :player-name="playerName"
        :selected-age="selectedAge"
        :game-started="gameStarted"
        @game-end="handleGameEnd"
        @game-ready="onGameReady"
      />
    </div>

    <!-- Скрытый компонент игры для предзагрузки -->
    <div v-if="currentScreen !== 'game'" style="display: none;">
      <P5Game 
        :player-name="'preload'"
        :selected-age="'4-5'"
        @game-end="() => {}"
      />
    </div>

    <!-- Экран окончания игры -->
    <GameOverScreen 
      v-if="currentScreen === 'gameOver'"
      :player-name="playerName"
      :score="score"
      @play-again="restartGame"
    />

  </div>
</template>

<script>
import { ref, nextTick } from 'vue'
import { gsap } from 'gsap'
import P5Game from './components/P5Game.vue'
import NameInputScreen from './components/screens/NameInputScreen.vue'
import TutorialScreen from './components/screens/TutorialScreen.vue'
import GameOverScreen from './components/screens/GameOverScreen.vue'

export default {
  name: 'App',
  components: {
    P5Game,
    NameInputScreen,
    TutorialScreen,
    GameOverScreen
  },
  setup() {
    const currentScreen = ref('name')
    const playerName = ref('')
    const selectedAge = ref('')
    const score = ref(0)
    const showLeafTransition = ref(false)
    const gameStarted = ref(false)
    const tutorialStep = ref(1)

    const nextScreen = () => {
      if (playerName.value.trim() && selectedAge.value) {
        currentScreen.value = 'tutorial'
      }
    }

    const startGame = () => {
      // Сначала показываем листья на текущем экране (туториал)
      showLeafTransition.value = true
      gameStarted.value = false
      
      // Ждем, пока DOM обновится, затем запускаем анимацию
      nextTick(() => {
        const leafLeft = document.querySelector('.leaf-left')
        const leafRight = document.querySelector('.leaf-right')
        
        if (leafLeft && leafRight) {
          // Анимация появления листьев
          gsap.fromTo(leafLeft, 
            { x: '-100%' },
            { x: '-30%', duration: 1, ease: 'power2.inOut' }
          )
          
          gsap.fromTo(leafRight, 
            { x: '100%' },
            { x: '30%', duration: 1, ease: 'power2.inOut' }
          )
          
          // Переходим к игре после того, как листья закрыли экран
          setTimeout(() => {
            currentScreen.value = 'game'
            score.value = 0
            
            // Ждем, пока DOM обновится после смены экрана
            nextTick(() => {
              // Находим листья на новом экране
              const newLeafLeft = document.querySelector('.leaf-left')
              const newLeafRight = document.querySelector('.leaf-right')
              
              if (newLeafLeft && newLeafRight) {
                // Устанавливаем начальную позицию для анимации исчезновения
                gsap.set(newLeafLeft, { x: '-30%' })
                gsap.set(newLeafRight, { x: '30%' })
                
                // Запускаем игру через небольшую задержку для загрузки
                setTimeout(() => {
                  gameStarted.value = true
                  
                  // Анимация исчезновения листьев
                  gsap.to(newLeafLeft, { x: '-150%', duration: 1, ease: 'power2.inOut' })
                  gsap.to(newLeafRight, { x: '150%', duration: 1, ease: 'power2.inOut' })
                  
                  // Скрываем листья после анимации
                  setTimeout(() => {
                    showLeafTransition.value = false
                  }, 1000)
                }, 500)
              }
            })
          }, 1000) // Ждем, пока листья закроют экран
        }
      })
    }

    const handleGameEnd = (finalScore) => {
      score.value = finalScore
      currentScreen.value = 'gameOver'
    }

    const onGameReady = () => {
      // Игра готова - ничего не делаем, так как убрали заглушку
    }

    const restartGame = () => {
      currentScreen.value = 'name'
      playerName.value = ''
      selectedAge.value = ''
      tutorialStep.value = 1
    }


    return {
      currentScreen,
      playerName,
      selectedAge,
      score,
      showLeafTransition,
      gameStarted,
      tutorialStep,
      nextScreen,
      startGame,
      handleGameEnd,
      onGameReady,
      restartGame
    }
  }
}
</script>

<style>
@font-face {
    font-family: 'BIPS';
    src: url('../assets/fonts/BIPS.TTF') format('truetype');
    font-weight: normal;
    font-style: normal;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    background: url('/assets/rooms/bg-ui.jpg') center/cover no-repeat;
    overflow: hidden;
    touch-action: manipulation;
    user-select: none;
    -webkit-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
}

#app {
    width: 100vw;
    height: 100vh;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
}

.title-font {
    font-family: 'BIPS', Arial, sans-serif;
}

.game-container {
    width: 100%;
    height: 100%;
    position: relative;
    overflow: hidden;
}

/* Стили для заглушки игры удалены - больше не нужны */

/* Анимация листьев с GSAP */
.leaf-transition {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 1000;
    pointer-events: none;
}

.leaf-left, .leaf-right {
    position: absolute;
    top: 0;
    width: 100%;
    height: 100%;
}

.leaf-left {
    left: 0;
}

.leaf-right {
    right: 0;
    transform: scaleX(-1); /* Отражаем правый лист по горизонтали */
}

.leaf-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

</style>