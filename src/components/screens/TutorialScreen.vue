<template>
  <div class="tutorial-screen">
    <div class="tutorial-background">
      <div class="background-characters">
        <div class="bg-char" v-for="i in 8" :key="i" :style="getBackgroundCharStyle(i)">
          <img :src="getRandomCharacter()" alt="Персонаж" class="bg-char-image">
        </div>
      </div>
    </div>
    
    <div class="tutorial-main">
      <div class="tutorial-header">
        <h1 class="tutorial-title">Обучение</h1>
      </div>
      
      <div class="tutorial-layout">
        <!-- Левая колонка с Алисой -->
        <div class="tutorial-left-column">
          <div class="tutorial-character">
            <img src="/assets/costumes/girl2.png" alt="Алиса" class="tutorial-avatar">
            <div class="character-speech">
              <p v-if="tutorialStep === 1">Привет, {{ playerName }}!</p>
              <p v-else-if="tutorialStep === 2">Слушай внимательно!</p>
              <p v-else>Готов(а) играть?</p>
            </div>
          </div>
        </div>
        
        <!-- Правая колонка с текстом -->
        <div class="tutorial-right-column">
          <div class="tutorial-content">
            <div class="tutorial-step" :key="tutorialStep">
              <!-- Шаг 1: Приветствие -->
              <div v-if="tutorialStep === 1" class="step-content">
                <div class="step-text">
                  <p class="greeting-text">
                    Привет! Я помогаю юным искателям профессий не потеряться в мире киберспорта!
                  </p>
                </div>
              </div>
          
              <!-- Шаг 2: Задача -->
              <div v-if="tutorialStep === 2" class="step-content">
                <div class="step-text">
                  <p class="task-text">
                    Многие зверята, как и ты, мечтают стать киберспортсменами, но не все знают, как начать свой путь. 
                    Твоя задача - помочь им найти правильную дорогу!
                  </p>
                </div>
              </div>
          
              <!-- Шаг 3: Правила игры -->
              <div v-if="tutorialStep === 3" class="step-content">
                <div class="step-text">
                  <p class="rules-text">
                    Лови падающих искателей профессий, чтобы они не потерялись! 
                    У тебя есть ровно 1 минута, чтобы поймать как можно больше ребят.
                  </p>
                </div>
              </div>
          
            </div>
          </div>
        </div>
      </div>
      
      <!-- Фиксированная панель навигации -->
      <div class="tutorial-navigation">
        <div class="progress-section">
          <div class="step-indicators">
            <div 
              v-for="step in 3" 
              :key="step" 
              class="step-dot"
              :class="{ active: tutorialStep === step }"
              @click="goToStep(step)"
            >
              <span class="dot-number">{{ step }}</span>
            </div>
          </div>
          <div class="step-counter">
            Шаг {{ tutorialStep }} из 3
          </div>
        </div>
        
        <div class="navigation-buttons">
          <button 
            v-if="tutorialStep > 1" 
            class="nav-button secondary" 
            @click="prevStep"
          >
            <span class="button-icon">←</span>
            <span class="button-text">Назад</span>
          </button>
          
          <button 
            v-if="tutorialStep < 3" 
            class="nav-button primary" 
            @click="nextStep"
          >
            <span class="button-text">Далее</span>
            <span class="button-icon">→</span>
          </button>
          
          <button 
            v-if="tutorialStep === 3" 
            class="nav-button primary start-game" 
            @click="startGame"
          >
            <span class="button-icon">🚀</span>
            <span class="button-text">Начать игру!</span>
            <span class="button-icon">🎮</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TutorialScreen',
  props: {
    playerName: {
      type: String,
      required: true
    },
    tutorialStep: {
      type: Number,
      default: 1
    }
  },
  emits: ['update:tutorialStep', 'startGame'],
  methods: {
    nextStep() {
      if (this.tutorialStep < 4) {
        this.$emit('update:tutorialStep', this.tutorialStep + 1);
      }
    },
    prevStep() {
      if (this.tutorialStep > 1) {
        this.$emit('update:tutorialStep', this.tutorialStep - 1);
      }
    },
    goToStep(step) {
      this.$emit('update:tutorialStep', step);
    },
    startGame() {
      this.$emit('startGame');
    },
    getMoodEmoji() {
      const moods = ['😊', '🤗', '😄', '😃', '🥰'];
      return moods[Math.floor(Math.random() * moods.length)];
    },
    getBackgroundCharStyle(index) {
      const positions = [
        { top: '5%', left: '3%', animationDelay: '0s' },
        { top: '15%', right: '5%', animationDelay: '1s' },
        { top: '35%', left: '2%', animationDelay: '0.5s' },
        { top: '45%', right: '3%', animationDelay: '1.5s' },
        { top: '65%', left: '4%', animationDelay: '2s' },
        { top: '75%', right: '2%', animationDelay: '0.8s' },
        { top: '25%', left: '1%', animationDelay: '1.2s' },
        { top: '85%', right: '4%', animationDelay: '2.5s' }
      ];
      return {
        ...positions[index - 1],
        animation: `float ${4 + Math.random() * 3}s ease-in-out infinite`
      };
    },
    getRandomCharacter() {
      const characters = [
        '/assets/costumes/capi.png',
        '/assets/costumes/croco.png',
        '/assets/costumes/dog.png',
        '/assets/costumes/hedge.png',
        '/assets/costumes/kanga.png',
        '/assets/costumes/octo.png',
        '/assets/costumes/pig.png',
        '/assets/costumes/snail.png',
        '/assets/costumes/tomcat.png'
      ];
      return characters[Math.floor(Math.random() * characters.length)];
    }
  }
}
</script>

<style scoped>
.button-text {
  width: 1005;
}
.tutorial-screen {
  width: 100%;
  height: 100vh;
  position: relative;
  background: linear-gradient(135deg, #ff8c42 0%, #ff6b35 50%, #ff9f4a 100%);
  overflow: hidden;
}

.tutorial-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('/assets/rooms/bg-ui.jpg') center/cover no-repeat;
  opacity: 0.1;
  z-index: 0;
}

.background-characters {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.bg-char {
  position: absolute;
  width: 50px;
  height: 50px;
  opacity: 0.4;
}

.bg-char-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.3);
}

.tutorial-main {
  position: relative;
  z-index: 2;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.tutorial-header {
  text-align: center;
  padding: 40px 20px 20px 20px;
  color: white;
}

.tutorial-title {
  font-size: 3.5rem;
  margin: 0;
  text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.3);
  font-family: 'BIPS', sans-serif;
  animation: slideInDown 0.8s ease-out;
}

.tutorial-layout {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  gap: 40px;
  min-height: 0;
}

.tutorial-left-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  max-width: 400px;
  animation: slideInLeft 0.8s ease-out;
}

.tutorial-character {
  position: relative;
  text-align: center;
}

.tutorial-avatar {
  width: 200px;
  height: 200px;
}

.character-speech {
  position: absolute;
  top: -60px;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  padding: 15px 20px;
  border-radius: 25px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  animation: wiggle 3s infinite;
  max-width: 200px;
}

.character-speech::after {
  content: '';
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 10px solid transparent;
  border-right: 10px solid transparent;
  border-top: 10px solid white;
}

.character-speech p {
  margin: 0;
  color: #ff8c42;
  font-weight: bold;
  font-size: 16px;
  font-family: 'BIPS', sans-serif;
}

.tutorial-right-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  max-width: 600px;
  animation: slideInRight 0.8s ease-out 0.3s both;
}

.tutorial-content {
  background: white;
  border-radius: 25px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  width: 100%;
  animation: slideInUp 0.8s ease-out 0.3s both;
}

.tutorial-step {
  width: 100%;
  max-width: 100%;
  animation: slideInUp 0.6s ease-out;
}

.step-content {
  text-align: center;
  padding: 2rem;
}

.step-character {
  position: relative;
  margin-bottom: 30px;
}

.step-avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 4px solid #ff8c42;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  animation: bounce 2s infinite;
}

.character-bubble {
  position: absolute;
  top: -50px;
  left: 50%;
  transform: translateX(-50%);
  background: #ff8c42;
  color: white;
  padding: 12px 18px;
  border-radius: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  animation: wiggle 3s infinite;
}

.character-bubble::after {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 8px solid transparent;
  border-right: 8px solid transparent;
  border-top: 8px solid #ff8c42;
}

.character-bubble p {
  margin: 0;
  font-weight: bold;
  font-size: 14px;
  font-family: 'BIPS', sans-serif;
}


.greeting-text, .task-text, .rules-text {
  color: #333;
  line-height: 1.6;
  font-size: 1.4rem;
  margin: 0;
  font-family: 'BIPS', sans-serif;
  text-align: center;
  width: 100%;
  max-width: 100%;
  padding: 0 20px;
}

.instructions-box {
  background: linear-gradient(135deg, #fff4e6, #ffe0b3);
  padding: 25px;
  border-radius: 20px;
  border-left: 5px solid #ff8c42;
  text-align: left;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.instructions-title {
  color: #ff8c42;
  margin-bottom: 20px;
  font-size: 1.4rem;
  font-family: 'BIPS', sans-serif;
  text-align: center;
}

.instructions-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.instruction-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 10px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.instruction-icon {
  font-size: 1.5rem;
  flex-shrink: 0;
}

.instruction-text {
  color: #555;
  font-size: 1.1rem;
  line-height: 1.4;
}

.tutorial-navigation {
  background: white;
  border-top: 4px solid #ff8c42;
  padding: 25px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  height: 13rem;
  box-shadow: 0 -5px 20px rgba(0, 0, 0, 0.1);
  flex-shrink: 0;
}

.progress-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.step-indicators {
  display: flex;
  gap: 15px;
}

.step-dot {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: #e0e0e0;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 3px solid transparent;
}

.step-dot:hover {
  background: #ffb366;
  transform: scale(1.1);
}

.step-dot.active {
  background: linear-gradient(135deg, #ff8c42, #ff6b35);
  transform: scale(1.2);
  box-shadow: 0 0 15px rgba(255, 140, 66, 0.5);
  border-color: white;
}

.dot-number {
  color: white;
  font-weight: bold;
  font-size: 18px;
  font-family: 'BIPS', sans-serif;
}

.step-dot:not(.active) .dot-number {
  color: #666;
}

.step-counter {
  color: #666;
  font-size: 16px;
  font-weight: bold;
  font-family: 'BIPS', sans-serif;
}

.navigation-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
  width: 100%;
  max-width: 400px;
}

.nav-button {
  padding: 15px 17px;
  border: none;
  border-radius: 25px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'BIPS', sans-serif;
  text-transform: uppercase;
  letter-spacing: 1px;
  display: flex;
  align-items: center;
  gap: 10px;
  justify-content: center;
  min-width: 140px;
  position: relative;
  overflow: hidden;
}

.nav-button.secondary {
  background: linear-gradient(135deg, #ffb366, #ff9f4a);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 179, 102, 0.3);
}

.nav-button.primary {
  background: linear-gradient(135deg, #ff8c42, #ff6b35);
  color: white;
  box-shadow: 0 4px 15px rgba(255, 140, 66, 0.3);
}

.nav-button.start-game {
  background: linear-gradient(135deg, #ff6b35, #ff5722);
  box-shadow: 0 6px 20px rgba(255, 107, 53, 0.4);
}

.nav-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(255, 140, 66, 0.4);
}

.button-icon {
  font-size: 1.2rem;
  transition: transform 0.3s ease;
}

.nav-button:hover .button-icon {
  transform: scale(1.2);
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-25px);
  }
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-20px);
  }
  60% {
    transform: translateY(-10px);
  }
}

@keyframes wiggle {
  0%, 7% {
    transform: translateX(-50%) rotateZ(0);
  }
  15% {
    transform: translateX(-50%) rotateZ(-12deg);
  }
  20% {
    transform: translateX(-50%) rotateZ(10deg);
  }
  25% {
    transform: translateX(-50%) rotateZ(-8deg);
  }
  30% {
    transform: translateX(-50%) rotateZ(6deg);
  }
  35% {
    transform: translateX(-50%) rotateZ(-4deg);
  }
  40%, 100% {
    transform: translateX(-50%) rotateZ(0);
  }
}

@keyframes slideInDown {
  from {
    opacity: 0;
    transform: translateY(-50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 1024px) {
  .tutorial-layout {
    flex-direction: column;
    gap: 30px;
    padding: 15px;
  }
  
  .tutorial-left-column {
    max-width: 100%;
  }
  
  .tutorial-right-column {
    max-width: 100%;
  }
  
  .tutorial-title {
    font-size: 3rem;
  }
}

@media (max-width: 768px) {
  .tutorial-title {
    font-size: 2.5rem;
  }
  
  .tutorial-layout {
    gap: 20px;
    padding: 10px;
  }
  
  .tutorial-avatar {
    width: 120px;
    height: 120px;
  }
  
  .character-speech {
    padding: 12px 16px;
    top: -50px;
  }
  
  .character-speech p {
    font-size: 14px;
  }
  
  .tutorial-content {
  
  }
  
  .greeting-text, .task-text, .rules-text {
    font-size: 1.2rem;
    padding: 0 10px;
  }
  
  .navigation-buttons {
    flex-direction: column;
    gap: 15px;
  }
  
  .nav-button {
    min-width: 120px;
  }
  
  .step-dot {
    width: 40px;
    height: 40px;
  }
  
  .dot-number {
    font-size: 16px;
  }
}
</style>
