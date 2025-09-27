<template>
  <div class="name-input-screen">
    <div class="screen-background">
      <div class="floating-characters">
        <div class="floating-char" v-for="i in 6" :key="i" :style="getFloatingStyle(i)">
          <img :src="getRandomCharacter()" alt="Персонаж" class="floating-image">
        </div>
      </div>
    </div>
    
    <div class="name-input-layout">
      <!-- Левая колонка с логотипом и заголовком -->
      <div class="left-column">
        <div class="header-section">
          <div class="header-character">
                <img src="/assets/costumes/girl2.png" alt="Алиса" class="header-avatar">
            <div class="character-speech">
              <p>Давай знакомиться!</p>
            </div>
          </div>
          
          <div class="header-content">
            <h1 class="main-title">Искатели профессий</h1>
            <h2 class="sub-title">Поймай искателей!</h2>
          </div>
        </div>
      </div>
      
      <!-- Правая колонка с формой -->
      <div class="right-column">
        <div class="form-card">
        <div class="input-section">
          <div class="input-group">
            <label class="input-label">
              <span class="label-icon">👋</span>
              Ваше имя:
            </label>
            <div class="input-wrapper">
              <input 
                :value="playerName" 
                @input="$emit('update:playerName', $event.target.value)"
                type="text" 
                placeholder="Введите ваше имя" 
                class="name-input"
                @keyup.enter="handleNext"
                maxlength="20"
              >
              <div class="input-decoration"></div>
            </div>
          </div>
          
          <div class="age-section">
            <label class="age-label">
              <span class="label-icon">🎂</span>
              Выберите возраст:
            </label>
            <div class="age-buttons">
              <button 
                class="age-button" 
                :class="{ selected: selectedAge === '4-5' }"
                @click="selectAge('4-5')"
                type="button"
              >
                <span class="age-icon">🌟</span>
                <span class="age-text">4-5 лет</span>
                <span class="age-emoji">👶</span>
              </button>
              <button 
                class="age-button" 
                :class="{ selected: selectedAge === '5-6' }"
                @click="selectAge('5-6')"
                type="button"
              >
                <span class="age-icon">⭐</span>
                <span class="age-text">5-6 лет</span>
                <span class="age-emoji">🧒</span>
              </button>
            </div>
          </div>
        </div>
        
        <div class="action-section">
          <button 
            class="continue-button" 
            @click="handleNext"
            :disabled="!canContinue"
            :class="{ disabled: !canContinue }"
          >
            <span class="button-icon">🚀</span>
            <span class="button-text">Продолжить</span>
            <span class="button-arrow">→</span>
          </button>
          
        </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'NameInputScreen',
  props: {
    playerName: {
      type: String,
      default: ''
    },
    selectedAge: {
      type: String,
      default: ''
    }
  },
  emits: ['update:playerName', 'update:selectedAge', 'next'],
  computed: {
    canContinue() {
      return this.playerName.trim().length > 0 && this.selectedAge.length > 0;
    }
  },
  methods: {
    selectAge(age) {
      this.$emit('update:selectedAge', age);
    },
    handleNext() {
      if (this.canContinue) {
        this.$emit('next');
      }
    },
    getFloatingStyle(index) {
      const positions = [
        { top: '10%', left: '5%', animationDelay: '0s' },
        { top: '20%', right: '10%', animationDelay: '1s' },
        { top: '60%', left: '8%', animationDelay: '2s' },
        { top: '70%', right: '5%', animationDelay: '1.5s' },
        { top: '40%', left: '3%', animationDelay: '0.5s' },
        { top: '80%', right: '8%', animationDelay: '2.5s' }
      ];
      return {
        ...positions[index - 1],
        animation: `float ${3 + Math.random() * 2}s ease-in-out infinite`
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
    },
  }
}
</script>

<style scoped>
.name-input-screen {
  width: 100%;
  height: 100vh;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #ff8c42 0%, #ff6b35 50%, #ff9f4a 100%);
}

.screen-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('/assets/rooms/bg-ui.jpg') center/cover no-repeat;
  opacity: 0.1;
  z-index: 0;
}

.floating-characters {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.floating-char {
  position: absolute;
  width: 60px;
  height: 60px;
  opacity: 0.6;
}

.floating-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  border: 3px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.name-input-layout {
  position: relative;
  z-index: 2;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  gap: 40px;
}

.left-column {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  max-width: 500px;
  animation: slideInLeft 0.8s ease-out;
}

.header-section {
  text-align: center;
  color: white;
}

.header-character {
  position: relative;
  margin-bottom: 30px;
}

.header-avatar {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 4px solid white;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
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

.header-content {
  color: white;
}

.main-title {
  font-size: 3.5rem;
  margin: 0 0 15px 0;
  text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.3);
  font-family: 'BIPS', sans-serif;
}

.sub-title {
  font-size: 1.8rem;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
  opacity: 0.9;
}

.right-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  max-width: 500px;
}

.form-card {
  background: white;
  border-radius: 25px;
  padding: 40px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
  width: 100%;
  animation: slideInRight 0.8s ease-out 0.3s both;
}

.input-section {
  margin-bottom: 30px;
}

.input-group {
  margin-bottom: 30px;
}

.input-label {
  display: block;
  margin-bottom: 15px;
  font-weight: bold;
  color: #333;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  gap: 10px;
}

.label-icon {
  font-size: 1.5rem;
}

.input-wrapper {
  position: relative;
}

.name-input {
  width: 100%;
  padding: 18px 20px;
  border: 3px solid #ff8c42;
  border-radius: 15px;
  font-size: 18px;
  text-align: center;
  background: #fff4e6;
  outline: none;
  transition: all 0.3s ease;
  font-family: 'BIPS', sans-serif;
  box-sizing: border-box;
}

.name-input:focus {
  border-color: #ff6b35;
  box-shadow: 0 0 15px rgba(255, 140, 66, 0.3);
  background: white;
}

.input-decoration {
  position: absolute;
  bottom: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 3px;
  background: linear-gradient(90deg, #ff8c42, #ff6b35);
  border-radius: 2px;
  transition: width 0.3s ease;
}

.name-input:focus + .input-decoration {
  width: 80%;
}

.age-section {
  margin-bottom: 20px;
}

.age-label {
  display: block;
  margin-bottom: 15px;
  font-weight: bold;
  color: #333;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  gap: 10px;
}

.age-buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
}

.age-button {
  flex: 1;
  padding: 20px 15px;
  border: 3px solid #e0e0e0;
  border-radius: 20px;
  background: white;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  position: relative;
  overflow: hidden;
  min-height: 100px;
}

.age-button:hover {
  border-color: #ff8c42;
  background: #fff4e6;
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(255, 140, 66, 0.2);
}

.age-button.selected {
  border-color: #ff8c42;
  background: linear-gradient(135deg, #ff8c42, #ff6b35);
  color: white;
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(255, 140, 66, 0.3);
}

.age-icon {
  font-size: 1.5rem;
}

.age-text {
  font-size: 16px;
  font-weight: bold;
  font-family: 'BIPS', sans-serif;
}

.age-emoji {
  font-size: 1.2rem;
}

.action-section {
  text-align: center;
}

.continue-button {
  background: linear-gradient(135deg, #ff8c42, #ff6b35);
  color: white;
  width: 100%;
  border: none;
  border-radius: 25px;
  padding: 20px 40px;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'BIPS', sans-serif;
  text-transform: uppercase;
  letter-spacing: 1px;
  box-shadow: 0 6px 20px rgba(255, 140, 66, 0.3);
  display: flex;
  align-items: center;
  gap: 10px;
  justify-content: center;
  min-width: 200px;
  position: relative;
  overflow: hidden;
}

.continue-button:hover:not(.disabled) {
  transform: translateY(-3px);
  background: linear-gradient(135deg, #ff7a2b, #ff5722);
  box-shadow: 0 8px 25px rgba(255, 122, 43, 0.4);
}

.continue-button.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}

.button-icon {
  font-size: 1.2rem;
}

.button-arrow {
  font-size: 1.2rem;
  transition: transform 0.3s ease;
}

.continue-button:hover:not(.disabled) .button-arrow {
  transform: translateX(5px);
}

.editor-button {
  background: linear-gradient(135deg, #6c757d, #495057);
  color: white;
  width: 100%;
  padding: 15px 20px;
  border: none;
  border-radius: 15px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-top: 10px;
  position: relative;
  overflow: hidden;
}

.editor-button:hover {
  transform: translateY(-3px);
  background: linear-gradient(135deg, #5a6268, #3d4043);
  box-shadow: 0 8px 25px rgba(108, 117, 125, 0.4);
}

.editor-button:hover .button-arrow {
  transform: rotate(15deg);
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px);
  }
  50% {
    transform: translateY(-20px);
  }
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-15px);
  }
  60% {
    transform: translateY(-7px);
  }
}

@keyframes wiggle {
  0%, 7% {
    transform: translateX(-50%) rotateZ(0);
  }
  15% {
    transform: translateX(-50%) rotateZ(-10deg);
  }
  20% {
    transform: translateX(-50%) rotateZ(8deg);
  }
  25% {
    transform: translateX(-50%) rotateZ(-6deg);
  }
  30% {
    transform: translateX(-50%) rotateZ(4deg);
  }
  35% {
    transform: translateX(-50%) rotateZ(-2deg);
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

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(50px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@media (max-width: 1024px) {
  .name-input-layout {
    flex-direction: column;
    gap: 30px;
    padding: 15px;
  }
  
  .left-column {
    max-width: 100%;
  }
  
  .right-column {
    max-width: 100%;
  }
  
  .main-title {
    font-size: 3rem;
  }
  
  .sub-title {
    font-size: 1.5rem;
  }
}

@media (max-width: 768px) {
  .name-input-layout {
    flex-direction: column;
    gap: 20px;
    padding: 10px;
  }
  
  .main-title {
    font-size: 2.5rem;
  }
  
  .sub-title {
    font-size: 1.2rem;
  }
  
  .form-card {
    padding: 30px 20px;
  }
  
  .age-buttons {
    flex-direction: column;
    gap: 10px;
  }
  
  .age-button {
    min-height: 80px;
  }
  
  .floating-char {
    width: 40px;
    height: 40px;
  }
  
  .header-avatar {
    width: 100px;
    height: 100px;
  }
  
  .character-speech {
    padding: 12px 16px;
  }
  
  .character-speech p {
    font-size: 14px;
  }
}

@media (max-width: 480px) {
  .name-input-layout {
    gap: 15px;
    padding: 5px;
  }
  
  .main-title {
    font-size: 2rem;
  }
  
  .sub-title {
    font-size: 1rem;
  }
  
  .form-card {
    padding: 20px 15px;
  }
  
  .header-avatar {
    width: 80px;
    height: 80px;
  }
  
  .character-speech {
    padding: 10px 14px;
    top: -50px;
  }
  
  .character-speech p {
    font-size: 12px;
  }
}
</style>
