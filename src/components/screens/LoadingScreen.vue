<template>
  <div class="loading-screen">
    <div class="loading-container">
      <div class="loading-character">
        <img src="/assets/costumes/girl.png" alt="Алиса" class="character-image">
        <div class="character-bubble">
          <p>Привет! Я Алиса!</p>
        </div>
      </div>
      
      <div class="loading-content">
        <h1 class="loading-title">Искатели профессий</h1>
        <h2 class="loading-subtitle">Поймай искателей!</h2>
        
        <div class="loading-progress-container">
          <div class="loading-spinner">
            <div class="spinner-ring"></div>
            <div class="spinner-ring"></div>
            <div class="spinner-ring"></div>
          </div>
          <div class="loading-text">{{ loadingStatus }}</div>
          <div class="loading-bar">
            <div class="loading-progress" :style="{ width: loadingProgress + '%' }"></div>
          </div>
          <div class="loading-percentage">{{ Math.round(loadingProgress) }}%</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'LoadingScreen',
  props: {
    loadingProgress: {
      type: Number,
      default: 0
    },
    loadingStatus: {
      type: String,
      default: 'Загрузка...'
    }
  }
}
</script>

<style scoped>
.loading-screen {
  width: 100%;
  height: 100vh;
  background: linear-gradient(135deg, #ff8c42 0%, #ff6b35 50%, #ff9f4a 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}

.loading-screen::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: url('/assets/rooms/bg-ui.jpg') center/cover no-repeat;
  opacity: 0.1;
  z-index: 0;
}

.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 40px;
  max-width: 500px;
  margin: 0 auto;
  padding: 40px;
  position: relative;
  z-index: 1;
}

.loading-character {
  position: relative;
  animation: bounce 2s infinite;
}

.character-image {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  border: 4px solid white;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

.character-bubble {
  position: absolute;
  top: -60px;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  padding: 15px 20px;
  border-radius: 20px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  animation: wiggle 3s infinite;
}

.character-bubble::after {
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

.character-bubble p {
  margin: 0;
  color: #ff8c42;
  font-weight: bold;
  font-size: 16px;
  font-family: 'BIPS', sans-serif;
}

.loading-content {
  text-align: center;
  color: white;
}

.loading-title {
  font-size: 3.5rem;
  margin: 0 0 10px 0;
  text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.3);
  font-family: 'BIPS', sans-serif;
  animation: slideInDown 1s ease-out;
}

.loading-subtitle {
  font-size: 1.8rem;
  margin: 0 0 40px 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
  animation: slideInUp 1s ease-out 0.3s both;
}

.loading-progress-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  width: 100%;
}

.loading-spinner {
  position: relative;
  width: 80px;
  height: 80px;
}

.spinner-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 4px solid transparent;
  border-radius: 50%;
  animation: spin 1.5s linear infinite;
}

.spinner-ring:nth-child(1) {
  border-top-color: #ff8c42;
  animation-delay: 0s;
}

.spinner-ring:nth-child(2) {
  border-right-color: #ff6b35;
  animation-delay: 0.5s;
}

.spinner-ring:nth-child(3) {
  border-bottom-color: #ff9f4a;
  animation-delay: 1s;
}

.loading-text {
  color: white;
  font-size: 20px;
  font-weight: bold;
  text-align: center;
  animation: pulse 2s infinite;
}

.loading-bar {
  width: 100%;
  height: 12px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 6px;
  overflow: hidden;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.1);
}

.loading-progress {
  height: 100%;
  background: linear-gradient(90deg, #ff8c42, #ff6b35, #ff9f4a);
  border-radius: 6px;
  transition: width 0.5s ease;
  box-shadow: 0 2px 8px rgba(255, 140, 66, 0.3);
}

.loading-percentage {
  color: white;
  font-size: 18px;
  font-weight: bold;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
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
    transform: translateX(-50%) rotateZ(-15deg);
  }
  20% {
    transform: translateX(-50%) rotateZ(10deg);
  }
  25% {
    transform: translateX(-50%) rotateZ(-10deg);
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

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

@keyframes pulse {
  0% { opacity: 0.6; }
  50% { opacity: 1; }
  100% { opacity: 0.6; }
}

@media (max-width: 768px) {
  .loading-title {
    font-size: 2.5rem;
  }
  
  .loading-subtitle {
    font-size: 1.4rem;
  }
  
  .character-image {
    width: 100px;
    height: 100px;
  }
  
  .loading-container {
    padding: 20px;
    gap: 30px;
  }
}
</style>
