<template>
  <div class="game-over-screen">
    <div class="celebration-background">
      <div class="celebration-particles">
        <div class="particle" v-for="i in 20" :key="i" :style="getParticleStyle(i)">
          {{ getRandomEmoji() }}
        </div>
      </div>
    </div>
    
    <div class="game-over-container">
      <div class="game-over-layout">
        <!-- Левая колонка с Алисой -->
        <div class="game-over-left-column">
          <div class="game-over-character">
            <img src="/assets/costumes/girl2.png" alt="Алиса" class="game-over-avatar">
            <div class="character-speech">
              <p>Отлично, {{ playerName }}!</p>
            </div>
          </div>
        </div>
        
        <!-- Правая колонка с результатами -->
        <div class="game-over-right-column">
          <div class="game-over-card">
            <div class="card-header">
              <h1 class="card-title">Результаты</h1>
            </div>
            
            <div class="card-content">
              <div class="score-display">
                <div class="score-container">
                  <div class="score-text">
                    Ты поймал(а) <span class="score-number">{{ score }}</span> искателей профессий!
                  </div>
                </div>
              </div>
              
              
              <div class="action-section">
                <button class="play-again-button" @click="playAgain">
                  <span class="button-text">Играть снова</span>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'GameOverScreen',
  props: {
    playerName: {
      type: String,
      required: true
    },
    score: {
      type: Number,
      required: true
    }
  },
  emits: ['playAgain'],
  methods: {
    playAgain() {
      this.$emit('playAgain');
    },
    getParticleStyle(index) {
      const positions = [
        { top: '10%', left: '10%', animationDelay: '0s' },
        { top: '20%', right: '15%', animationDelay: '0.5s' },
        { top: '30%', left: '20%', animationDelay: '1s' },
        { top: '40%', right: '25%', animationDelay: '1.5s' },
        { top: '50%', left: '15%', animationDelay: '2s' },
        { top: '60%', right: '20%', animationDelay: '0.3s' },
        { top: '70%', left: '25%', animationDelay: '0.8s' },
        { top: '80%', right: '10%', animationDelay: '1.3s' },
        { top: '15%', left: '30%', animationDelay: '1.8s' },
        { top: '25%', right: '30%', animationDelay: '0.2s' },
        { top: '35%', left: '35%', animationDelay: '0.7s' },
        { top: '45%', right: '35%', animationDelay: '1.2s' },
        { top: '55%', left: '40%', animationDelay: '1.7s' },
        { top: '65%', right: '40%', animationDelay: '0.4s' },
        { top: '75%', left: '45%', animationDelay: '0.9s' },
        { top: '85%', right: '45%', animationDelay: '1.4s' },
        { top: '12%', left: '50%', animationDelay: '1.9s' },
        { top: '22%', right: '50%', animationDelay: '0.6s' },
        { top: '32%', left: '55%', animationDelay: '1.1s' },
        { top: '42%', right: '55%', animationDelay: '1.6s' }
      ];
      return {
        ...positions[index - 1],
        animation: `float ${2 + Math.random() * 3}s ease-in-out infinite`
      };
    },
    getRandomEmoji() {
      const emojis = ['🎉', '🎊', '⭐', '🌟', '✨', '🎈', '🎁', '🏆', '🥳', '🎯'];
      return emojis[Math.floor(Math.random() * emojis.length)];
    },
    getAchievementClass() {
      if (this.score >= 20) return 'excellent';
      if (this.score >= 15) return 'great';
      if (this.score >= 10) return 'good';
      return 'encourage';
    },
    getAchievementIcon() {
      if (this.score >= 20) return '🏆';
      if (this.score >= 15) return '🌟';
      if (this.score >= 10) return '👍';
      return '💪';
    },
    getAchievementTitle() {
      if (this.score >= 20) return 'Превосходно!';
      if (this.score >= 15) return 'Отлично!';
      if (this.score >= 10) return 'Хорошо!';
      return 'Не сдавайся!';
    },
    getAchievementDescription() {
      if (this.score >= 20) return 'Ты настоящий мастер помощи!';
      if (this.score >= 15) return 'Ты хорошо справился(лась)!';
      if (this.score >= 10) return 'Продолжай тренироваться!';
      return 'Попробуй еще раз!';
    }
  }
}
</script>

<style scoped>
.game-over-screen {
  width: 100%;
  height: 100vh;
  background: linear-gradient(135deg, #ff8c42 0%, #ff6b35 50%, #ff9f4a 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.celebration-background {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1;
}

.celebration-particles {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
}

.particle {
  position: absolute;
  font-size: 2rem;
  animation: float 3s ease-in-out infinite;
  opacity: 0.8;
}

.game-over-container {
  position: relative;
  z-index: 2;
  width: 100%;
  max-width: 1000px;
  padding: 20px;
  animation: slideInUp 0.8s ease-out;
}

.game-over-layout {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 40px;
  width: 100%;
}

.game-over-left-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  max-width: 400px;
  animation: slideInLeft 0.8s ease-out;
}

.game-over-character {
  position: relative;
  text-align: center;
}

.game-over-avatar {
  width: 300px;
  height: 300px;
}

.character-speech {
  position: absolute;
  top: -80px;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  padding: 20px 25px;
  border-radius: 30px;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.2);
  animation: wiggle 3s infinite;
  max-width: 250px;
}

.character-speech::after {
  content: '';
  position: absolute;
  bottom: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 15px solid transparent;
  border-right: 15px solid transparent;
  border-top: 15px solid white;
}

.character-speech p {
  margin: 0;
  color: #ff8c42;
  font-weight: bold;
  font-size: 20px;
  font-family: 'BIPS', sans-serif;
}

.game-over-right-column {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  max-width: 600px;
  animation: slideInRight 0.8s ease-out 0.3s both;
}

.game-over-card {
  background: white;
  border-radius: 30px;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.3);
  overflow: hidden;
  animation: bounceIn 1s ease-out;
}

.card-header {
  background: linear-gradient(135deg, #ff8c42 0%, #ff6b35 100%);
  padding: 30px;
  text-align: center;
  color: white;
}

.header-celebration {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 15px;
}

.celebration-icon {
  font-size: 2.5rem;
  animation: bounce 2s infinite;
}

.card-title {
  font-size: 2.5rem;
  margin: 0;
  text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.3);
  font-family: 'BIPS', sans-serif;
}

.card-content {
  padding: 40px 30px;
}

.congratulations-section {
  text-align: center;
}

.congratulations-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
  animation: slideInDown 0.8s ease-out;
}

.congratulations-icon {
  font-size: 2rem;
  animation: bounce 2s infinite;
}

.congratulations-text {
  color: #ff8c42;
  font-size: 2.5rem;
  margin: 0;
  font-family: 'BIPS', sans-serif;
  animation: bounceIn 1s ease-out;
}

.score-display {
  margin-bottom: 40px;
  animation: slideInUp 0.8s ease-out 0.3s both;
}

.score-container {
  margin-bottom: 30px;
}

.score-text {
  color: #333;
  font-size: 2rem;
  font-family: 'BIPS', sans-serif;
  text-align: center;
  line-height: 1.4;
}

.score-number {
  color: #ff8c42;
  font-size: 2.5rem;
  font-weight: bold;
  font-family: 'BIPS', sans-serif;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
  animation: countUp 1.5s ease-out 0.5s both;
}


.action-section {
  text-align: center;
  animation: slideInUp 0.8s ease-out 0.6s both;
}

.play-again-button {
  background: linear-gradient(135deg, #ff8c42, #ff6b35);
  color: white;
  border: none;
  width: 100%;
  border-radius: 30px;
  padding: 20px 40px;
  font-size: 20px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'BIPS', sans-serif;
  text-transform: uppercase;
  letter-spacing: 1px;
  box-shadow: 0 8px 25px rgba(255, 140, 66, 0.3);
  display: flex;
  align-items: center;
  gap: 15px;
  justify-content: center;
  min-width: 250px;
  position: relative;
  overflow: hidden;
}

.play-again-button:hover {
  transform: translateY(-4px);
  background: linear-gradient(135deg, #ff7a2b, #ff5722);
  box-shadow: 0 12px 35px rgba(255, 122, 43, 0.4);
}

.button-icon {
  font-size: 1.3rem;
  transition: transform 0.3s ease;
}

.play-again-button:hover .button-icon {
  transform: scale(1.2) rotate(360deg);
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px) rotate(0deg);
  }
  50% {
    transform: translateY(-30px) rotate(180deg);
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

@keyframes bounceIn {
  0% {
    opacity: 0;
    transform: scale(0.3);
  }
  50% {
    opacity: 1;
    transform: scale(1.05);
  }
  70% {
    transform: scale(0.9);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes countUp {
  from {
    opacity: 0;
    transform: scale(0.5);
  }
  to {
    opacity: 1;
    transform: scale(1);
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

@keyframes twinkle {
  0%, 100% {
    opacity: 0.3;
    transform: scale(0.8);
  }
  50% {
    opacity: 1;
    transform: scale(1.2);
  }
}

@keyframes shine {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(100%);
  }
}

@keyframes wiggle {
  0%, 7% {
    transform: translateX(-50%) rotateZ(0);
  }
  15% {
    transform: translateX(-50%) rotateZ(-5deg);
  }
  20% {
    transform: translateX(-50%) rotateZ(5deg);
  }
  25% {
    transform: translateX(-50%) rotateZ(-3deg);
  }
  30% {
    transform: translateX(-50%) rotateZ(2deg);
  }
  35% {
    transform: translateX(-50%) rotateZ(-1deg);
  }
  40%, 100% {
    transform: translateX(-50%) rotateZ(0);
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
  .game-over-layout {
    flex-direction: column;
    gap: 30px;
  }
  
  .game-over-left-column {
    max-width: 100%;
  }
  
  .game-over-right-column {
    max-width: 100%;
  }
}

@media (max-width: 768px) {
  .game-over-container {
    padding: 15px;
  }
  
  .game-over-layout {
    gap: 20px;
  }
  
  .game-over-avatar {
    width: 150px;
    height: 150px;
  }
  
  .character-speech {
    padding: 15px 20px;
    top: -60px;
  }
  
  .character-speech p {
    font-size: 16px;
  }
  
  .card-content {
    padding: 30px 20px;
  }
  
  .score-text {
    font-size: 1.5rem;
  }
  
  .score-number {
    font-size: 2rem;
  }
  
  .play-again-button {
    min-width: 200px;
    padding: 18px 30px;
    font-size: 18px;
  }
}
</style>
