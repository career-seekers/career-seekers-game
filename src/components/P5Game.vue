<template>
  <div ref="gameContainer" class="p5-game-container"></div>
</template>

<style>
@keyframes confetti-fall {
  0% {
    transform: translateY(-100vh) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(100vh) rotate(360deg);
    opacity: 0;
  }
}
</style>

<script>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import p5 from 'p5'

export default {
  name: 'P5Game',
  props: {
    playerName: String,
    selectedAge: String,
    gameStarted: Boolean,
    onGameEnd: Function
  },
  setup(props, { emit }) {
    const gameContainer = ref(null)
    let p5Instance = null
    let gameState = {
      score: 0,
      timeLeft: 60,
      playerX: 0,
      fallingCharacters: [],
      gameRunning: false,
      characterImages: [],
      playerImage: null,
      backgroundImage: null,
          cloudImages: {
            topLeft: null,
            topRight: null,
            bottomLeft: null,
            bottomRight: null
          },
      catchEffects: [],
      difficulty: 1,
      lastSpawnTime: 0,
      spawnInterval: 2000, // Начальный интервал появления (2 секунды)
      minSpawnInterval: 500, // Минимальный интервал (0.5 секунды)
      characterSpeed: 2, // Начальная скорость
      // Жизни для режима 5-6 лет
      lives: 3,
      isAdvancedMode: false, // Режим для детей 5-6 лет
      maxCharacterSpeed: 8, // Максимальная скорость
      bipsFont: null, // Шрифт BIPS
      playerFacingRight: true, // Направление взгляда девочки
      playerIdleFrame: 0, // Кадр idle анимации
      missedCharacters: [], // Пропущенные персонажи
      speechBubbles: [], // Облачки с фразами
      catchPhrases: [
        "Отлично!",
        "Молодец!",
        "Супер!",
        "Класс!",
        "Ура!",
        "Браво!",
        "Замечательно!",
        "Превосходно!"
      ],
      // Звуки
      sounds: {
        bgMusic: null,
        catchSound: null,
        missSound: null,
        timerSound: null,
        resultsSound: null
      },
      timerWarningPlayed: false, // Флаг для звука предупреждения о времени
      rails: [
  { side: 'left', platform: { x: 300, y: 200, width: 300, height: 30, angle: 0.2 }, offsetX: -200, offsetY: 50 },
  { side: 'left', platform: { x: 300, y: 300, width: 300, height: 30, angle: 0.2 }, offsetX: -200, offsetY: 50 },
  { side: 'right', platform: { x: 900, y: 200, width: 300, height: 30, angle: -0.2 }, offsetX: 200, offsetY: 50 },
  { side: 'right', platform: { x: 900, y: 300, width: 300, height: 30, angle: -0.2 }, offsetX: 200, offsetY: 50 }
]
    }

    const characterImagePaths = [
      '/assets/costumes/capi.png',
      '/assets/costumes/capi1.png',
      '/assets/costumes/capi2.png',
      '/assets/costumes/capi3.png',
      '/assets/costumes/croco.png',
      '/assets/costumes/dog.png',
      '/assets/costumes/hedge.png',
      '/assets/costumes/kanga.png',
      '/assets/costumes/octo.png',
      '/assets/costumes/pig.png',
      '/assets/costumes/snail.png',
      '/assets/costumes/tomcat.png'
    ]

    const sketch = (p) => {
      p.preload = () => {
        // Изображения уже загружены в прелоадере, просто создаем объекты
        gameState.playerImage = p.loadImage('/assets/costumes/girl.png')
        gameState.backgroundImage = p.loadImage('/assets/rooms/bg-game.jpg')
        gameState.branchImage = p.loadImage('/assets/costumes/branch.png')
        gameState.cloudImage = p.loadImage('/assets/costumes/cloud.png')
        gameState.logoImage = p.loadImage('/assets/logo.png')
        
            // Загружаем изображения облаков
            gameState.cloudImages.topLeft = p.loadImage('/assets/costumes/cloud.svg')
            gameState.cloudImages.topRight = p.loadImage('/assets/costumes/cloud.svg')
            gameState.cloudImages.bottomLeft = p.loadImage('/assets/costumes/cloud.svg')
            gameState.cloudImages.bottomRight = p.loadImage('/assets/costumes/cloud.svg')
        
        characterImagePaths.forEach(path => {
          gameState.characterImages.push(p.loadImage(path))
        })
        
        // Шрифт уже загружен в прелоадере
        gameState.bipsFont = p.loadFont('/assets/fonts/BIPS.TTF')
        
        // Загружаем звуки через HTML5 Audio
        gameState.sounds.bgMusic = new Audio('/assets/sound/bg-music.mp3')
        gameState.sounds.catchSound = new Audio('/assets/sound/yay.wav')
        gameState.sounds.missSound = new Audio('/assets/sound/fault.wav')
        gameState.sounds.timerSound = new Audio('/assets/sound/tiktak.wav')
        gameState.sounds.resultsSound = new Audio('/assets/sound/tada.flac')
        
        // Настраиваем звуки
        gameState.sounds.bgMusic.loop = true
        gameState.sounds.bgMusic.volume = 0.3
        gameState.sounds.catchSound.volume = 0.5
        gameState.sounds.missSound.volume = 0.4
        gameState.sounds.timerSound.volume = 0.6
        gameState.sounds.resultsSound.volume = 0.7
      }

      p.setup = () => {
        const canvas = p.createCanvas(p.windowWidth, p.windowHeight)
        canvas.parent(gameContainer.value)
        p.rectMode(p.CENTER)
        p.imageMode(p.CENTER)
        p.textAlign(p.CENTER, p.CENTER)
        
        gameState.playerX = p.width / 2
        gameState.gameRunning = false // Игра не запущена до нажатия "Готов!"
        
        // Определяем режим игры на основе возраста
        gameState.isAdvancedMode = props.selectedAge === '5-6'
        if (gameState.isAdvancedMode) {
          // Режим для детей 5-6 лет: повышенная скорость и жизни
          gameState.characterSpeed = 3 // Начальная скорость выше
          gameState.spawnInterval = 1500 // Более частые появления
          gameState.lives = 3 // 3 жизни
        } else {
          // Обычный режим для детей 4-5 лет
          gameState.characterSpeed = 2
          gameState.spawnInterval = 2000
          gameState.lives = 0 // Без жизней
        }
        
        // Уведомляем родительский компонент, что игра готова
        emit('game-ready')
        
        // Запускаем игровой цикл
        setInterval(() => {
          if (gameState.gameRunning) {
            gameState.timeLeft--
            
            // Звук предупреждения о времени (последние 10 секунд)
            if (gameState.timeLeft <= 10 && gameState.timeLeft > 0 && !gameState.timerWarningPlayed) {
              if (gameState.sounds.timerSound) {
                gameState.sounds.timerSound.currentTime = 0 // Сбрасываем на начало
                gameState.sounds.timerSound.play().catch(e => console.log('Не удалось воспроизвести звук предупреждения:', e))
              }
              gameState.timerWarningPlayed = true
            }
            
            if (gameState.timeLeft <= 0) {
              endGame()
            }
          }
        }, 1000)
        
        // Игра готова к запуску
        console.log('P5.js игра инициализирована и готова!')
      }

      p.draw = () => {
        // Рисуем фоновое изображение
        if (gameState.backgroundImage) {
          p.imageMode(p.CORNER)
          p.image(gameState.backgroundImage, 0, 0, p.width, p.height)
          p.imageMode(p.CENTER) // Возвращаем режим для остальных изображений
        } else {
          // Фон с градиентом если изображение не загружено
          drawGradientBackground(p)
        }
        
        if (gameState.gameRunning) {
          // Рисуем рейки
          drawRails(p)
          
          // Обновляем и рисуем падающих персонажей
          updateFallingCharacters(p)
          
          // Рисуем игрока
          drawPlayer(p)
          
          // Обновляем эффекты ловли
          updateCatchEffects(p)
          
          // Рисуем UI
          drawGameUI(p)
        }
      }

      p.windowResized = () => {
        p.resizeCanvas(p.windowWidth, p.windowHeight)
        gameState.playerX = p.width / 2
      }

      p.touchStarted = () => {
        if (gameState.gameRunning) {
          gameState.playerX = p.mouseX
        }
        return false
      }

      p.touchMoved = () => {
        if (gameState.gameRunning) {
          gameState.playerX = p.mouseX
        }
        return false
      }

      p.mousePressed = () => {
        if (gameState.gameRunning) {
          gameState.playerX = p.mouseX
        }
      }

      p.mouseDragged = () => {
        if (gameState.gameRunning) {
          gameState.playerX = p.mouseX
        }
      }

      p.keyPressed = () => {
        if (gameState.gameRunning) {
          if (p.key === 'ArrowLeft') {
            gameState.playerX = p.max(40, gameState.playerX - 20)
          } else if (p.key === 'ArrowRight') {
            gameState.playerX = p.min(p.width - 40, gameState.playerX + 20)
          }
        }
      }
    }

    const drawGradientBackground = (p) => {
      // Создаем градиентный фон
      for (let i = 0; i <= p.height; i++) {
        const inter = p.map(i, 0, p.height, 0, 1)
        const c = p.lerpColor(p.color(135, 206, 235), p.color(152, 251, 152), inter)
        p.stroke(c)
        p.line(0, i, p.width, i)
      }
    }

    const drawRails = (p) => {
  gameState.rails.forEach((rail) => {
    if (rail.platform && gameState.branchImage) {
      p.push()
      const scaleX = p.width / 1200
      const scaleY = p.height / 800
      const scaledX = rail.platform.x * scaleX + (rail.offsetX || 0)
      const scaledY = rail.platform.y * scaleY + (rail.offsetY || 0)
      const scaledWidth = rail.platform.width * scaleX
      const scaledHeight = rail.platform.height * scaleY

      p.translate(scaledX, scaledY)
      p.rotate(rail.platform.angle)

      if (rail.side === 'right') {
        // Отзеркаливаем ветку по горизонтали
        p.scale(-1, 1)
      }

      p.image(
        gameState.branchImage,
        0,
        0,
        scaledWidth,
        scaledHeight * 2
      )
      p.pop()
    }
  })
}



    const updateFallingCharacters = (p) => {
      // Увеличиваем сложность со временем
      updateDifficulty()
      
      // Создаем новых персонажей по интервалу только если игра запущена
      if (gameState.gameRunning) {
        const currentTime = Date.now()
        if (currentTime - gameState.lastSpawnTime > gameState.spawnInterval) {
          createFallingCharacter(p)
          gameState.lastSpawnTime = currentTime
        }
      }

      // Обновляем существующих персонажей только если игра запущена
      if (gameState.gameRunning) {
        gameState.fallingCharacters = gameState.fallingCharacters.filter(character => {
        // НЕ удаляем пойманных персонажей - они должны остаться для анимации побега
        // if (character.caught) return false

        // Обновляем анимацию появления
        const currentTime = Date.now()
        const timeSinceSpawn = currentTime - character.spawnTime
        
        if (timeSinceSpawn < character.fadeInDuration) {
          // Плавное появление
          character.alpha = timeSinceSpawn / character.fadeInDuration
        } else {
          character.alpha = 1 // Полная непрозрачность
        }

        // Движение персонажа
        if (character.phase === 'rolling') {
          // Качение по наклонной рейке
          if (character.rail.platform) {
            // Масштабируем координаты платформы к размеру экрана
            const scaleX = p.width / 1200
const scaleY = p.height / 800
const scaledX = character.rail.platform.x * scaleX + (character.rail.offsetX || 0)
const scaledY = character.rail.platform.y * scaleY + (character.rail.offsetY || 0)
const scaledWidth = character.rail.platform.width * scaleX

if (character.rail.side === 'left') {
  character.x += character.speed
  const platformY = scaledY + (character.x - scaledX) * Math.tan(character.rail.platform.angle)
  character.y = platformY - 15
  if (character.x >= scaledX + scaledWidth / 2) {
    character.phase = 'falling'
    character.fallStartX = character.x
    character.fallStartTime = Date.now()
  }
} else {
  character.x -= character.speed
  const platformY = scaledY + (character.x - scaledX) * Math.tan(character.rail.platform.angle)
  character.y = platformY - 15
  if (character.x <= scaledX - scaledWidth / 2) {
    character.phase = 'falling'
    character.fallStartX = character.x
    character.fallStartTime = Date.now()
  }
}

          } else {
            // Fallback к старой логике
            if (character.rail.side === 'left') {
              character.x += character.speed
              character.y += character.speed * Math.sin(character.rail.angle)
              // Проверяем, дошел ли до конца рейки
              if (character.x >= character.rail.x * p.width + 100) {
                character.phase = 'falling'
                character.fallStartX = character.x
                character.fallStartTime = Date.now() // Запоминаем время начала падения
              }
            } else {
              character.x -= character.speed
              character.y += character.speed * Math.sin(character.rail.angle)
              // Проверяем, дошел ли до конца рейки
              if (character.x <= character.rail.x * p.width - 100) {
                character.phase = 'falling'
                character.fallStartX = character.x
                character.fallStartTime = Date.now() // Запоминаем время начала падения
              }
            }
          }
        } else if (character.phase === 'falling') {
          // Падение вертикально вниз с покачиванием
          character.y += character.speed * 2
          
          // Обновляем время покачивания
          character.wiggleTime += 0.1
          
          // Добавляем покачивание по X-координате
          const wiggleOffset = Math.sin(character.wiggleTime * character.wiggleSpeed) * character.wiggleAmplitude
          character.x = character.fallStartX + wiggleOffset
        }

        // Проверка столкновения с игроком
        if (character.phase === 'falling' && 
            character.y > p.height - 170 && 
            character.y < p.height - 70 &&
            p.abs(character.x - gameState.playerX) < 60) {
          character.caught = true
          character.phase = 'running'
          character.catchY = character.y // Сохраняем Y-координату места ловли
          gameState.score++
          createCatchEffect(character.x, character.y)
          createSpeechBubble(character.x, character.y)
          
          // Воспроизводим звук успешной ловли
          if (gameState.sounds.catchSound) {
            gameState.sounds.catchSound.currentTime = 0 // Сбрасываем на начало
            gameState.sounds.catchSound.play().catch(e => console.log('Не удалось воспроизвести звук ловли:', e))
          }
          // НЕ возвращаем false - персонаж должен остаться в массиве
        }

        // Обработка пропущенных персонажей (только если не в фазе running)
        if (character.phase === 'falling' && character.y > p.height + 50) {
          // Персонаж упал за экран - добавляем красный крестик
          gameState.missedCharacters.push({
            x: character.x,
            y: p.height - 120,
            life: 1.0,
            size: 0
          })
          
          // В режиме 5-6 лет отнимаем жизнь
          if (gameState.isAdvancedMode) {
            gameState.lives--
            console.log(`Потеряна жизнь! Осталось: ${gameState.lives}`)
            
            // Проверяем окончание игры по жизням
            if (gameState.lives <= 0) {
              endGame()
              return false
            }
          }
          
          // Воспроизводим звук пропуска
          if (gameState.sounds.missSound) {
            gameState.sounds.missSound.currentTime = 0 // Сбрасываем на начало
            gameState.sounds.missSound.play().catch(e => console.log('Не удалось воспроизвести звук пропуска:', e))
          }
          
          return false
        }

        // Анимация побега пойманных персонажей
        if (character.phase === 'running') {
          // Определяем ближайший край экрана от центра
          const centerX = p.width / 2
          const distanceToLeft = character.x
          const distanceToRight = p.width - character.x
          
          if (distanceToLeft < distanceToRight) {
            // Бежим влево
            character.x -= character.speed * 2
          } else {
            // Бежим вправо
            character.x += character.speed * 2
          }
          
          // Y остается на том же уровне, где был пойман (фиксируем только один раз)
          if (!character.catchYFixed) {
            character.catchY = p.height - 100 // Уровень девочки
            character.catchYFixed = true
            // Инициализируем анимационные параметры
            character.animationTime = 0
            character.bounceOffset = 0
            character.wiggleOffset = 0
            // Случайные параметры анимации для каждого персонажа
            character.bounceSpeed = 2 + Math.random() * 2 // Скорость подпрыгивания
            character.wiggleSpeed = 3 + Math.random() * 2 // Скорость покачивания
            character.bounceAmplitude = 6 + Math.random() * 4 // Амплитуда подпрыгивания
            character.wiggleAmplitude = 2 + Math.random() * 2 // Амплитуда покачивания
          }
          
          // Анимация подпрыгивания с случайными параметрами
          character.animationTime += 0.2
          character.bounceOffset = Math.sin(character.animationTime * character.bounceSpeed) * character.bounceAmplitude
          character.wiggleOffset = Math.sin(character.animationTime * character.wiggleSpeed) * character.wiggleAmplitude
          
          character.y = character.catchY + character.bounceOffset
          
          // Отладочная информация (убрано для чистоты консоли)
          // console.log(`Персонаж бежит: x=${character.x}, y=${character.y}, catchY=${character.catchY}`)
          
          // Удаляем персонажа, когда он убежал за экран
          if (character.x < -100 || character.x > p.width + 100) {
            // Создаем облачко с благодарностью
            createThankYouBubble(character.x, character.y)
            return false
          }
        }

        // Не удаляем персонажей в фазе running
        if (character.phase === 'running') {
          return true
        }
        
        // Удаляем только падающих персонажей, которые упали за экран
        if (character.phase === 'falling' && character.y > p.height + 100) {
          console.log(`Удаляем падающего персонажа: x=${character.x}, y=${character.y}`)
          return false
        }
        
        return true
        })
      }

      // Рисуем персонажей только если игра запущена
      if (gameState.gameRunning) {
        gameState.fallingCharacters.forEach(character => {
        if (!character.caught || character.phase === 'running') {
          // if (character.phase === 'running') {
          //   console.log(`Отрисовываем бегущего персонажа: x=${character.x}, y=${character.y}`)
          // }
          p.push()
          p.translate(character.x, character.y)
          
          // Применяем прозрачность для плавного появления
          p.tint(255, 255, 255, character.alpha * 255)
          
          if (character.phase === 'rolling') {
            p.rotate(character.rotation)
            character.rotation += 0.1 // Вращение при качении
          } else if (character.phase === 'falling') {
            // Покачивание для падающих персонажей
            const wiggleRotation = Math.sin(character.wiggleTime * character.wiggleSpeed) * 0.2
            p.rotate(wiggleRotation)
          } else if (character.phase === 'running') {
            // Покачивание для бегущих персонажей
            p.rotate(character.wiggleOffset * 0.1)
          }
          
          p.image(character.image, 0, 0, 100, 100)
          
          // Убираем облачко у персонажей - теперь только фон для текста
          
          p.pop()
        }
        })
      }
    }

    const updateDifficulty = () => {
      // Увеличиваем сложность каждые 10 секунд только если игра запущена
      if (!gameState.gameRunning) return
      
      const timeElapsed = 60 - gameState.timeLeft
      const difficultyLevel = Math.floor(timeElapsed / 10) + 1
      
      if (difficultyLevel > gameState.difficulty) {
        gameState.difficulty = difficultyLevel
        
        // Уменьшаем интервал появления
        gameState.spawnInterval = Math.max(
          gameState.minSpawnInterval,
          gameState.spawnInterval - 200
        )
        
        // Увеличиваем скорость
        gameState.characterSpeed = Math.min(
          gameState.maxCharacterSpeed,
          gameState.characterSpeed + 0.5
        )
      }
    }

    const createFallingCharacter = (p) => {
  // Выбираем случайную рейку
  const availableRails = gameState.rails.filter(rail => !rail.active)
  if (availableRails.length === 0) return
  
  const rail = availableRails[p.floor(p.random(availableRails.length))]
  rail.active = true
  
  // Определяем начальную позицию на основе платформы
  let startX, startY
  if (rail.platform) {
    const scaleX = p.width / 1200
    const scaleY = p.height / 800
    const scaledX = rail.platform.x * scaleX + (rail.offsetX || 0)
    const scaledY = rail.platform.y * scaleY + (rail.offsetY || 0)
    const scaledWidth = rail.platform.width * scaleX

    if (rail.side === 'left') {
      startX = scaledX - scaledWidth / 2 - 5
      const platformY = scaledY + (startX - scaledX) * Math.tan(rail.platform.angle)
      startY = platformY - 15
    } else {
      startX = scaledX + scaledWidth / 2 + 5
      const platformY = scaledY + (startX - scaledX) * Math.tan(rail.platform.angle)
      startY = platformY - 15
    }
  } else {
    // fallback
    if (rail.side === 'left') {
      startX = rail.x * p.width - 120
      startY = rail.y * p.height - 20
    } else {
      startX = rail.x * p.width + 120
      startY = rail.y * p.height - 20
    }
  }

   const character = {
     x: startX,
     y: startY,
     speed: gameState.characterSpeed,
     image: gameState.characterImages[p.floor(p.random(gameState.characterImages.length))],
     caught: false,
     rotation: 0,
     rail: rail,
     phase: 'rolling',
     wiggleTime: 0,
     wiggleSpeed: 2 + Math.random() * 2,
     wiggleAmplitude: 3 + Math.random() * 2,
     fallStartTime: 0,
     // Анимация появления
     spawnTime: Date.now(),
     fadeInDuration: 1000, // 1 секунда на появление
     alpha: 0 // Начинаем с полной прозрачности
   }
  gameState.fallingCharacters.push(character)

  // Освобождаем рейку через время
  setTimeout(() => {
    rail.active = false
  }, 5000)
}

    const drawPlayer = (p) => {
      if (gameState.playerImage) {
        // Обновляем направление взгляда
        const centerX = p.width / 2
        gameState.playerFacingRight = gameState.playerX > centerX
        
        // Обновляем idle анимацию
        gameState.playerIdleFrame += 0.1
        
        p.push()
        p.translate(gameState.playerX, p.height - 100)
        
        // Поворачиваем спрайт в зависимости от направления
        if (!gameState.playerFacingRight) {
          p.scale(-1, 1)
        }
        
        // Idle анимация - легкое покачивание
        const idleOffset = Math.sin(gameState.playerIdleFrame) * 2
        
        p.image(gameState.playerImage, 0, idleOffset, 100, 120)
        p.pop()
      }
    }

    const createCatchEffect = (x, y) => {
      gameState.catchEffects.push({
        x: x,
        y: y,
        life: 1.0,
        size: 0
      })
    }

    const createSpeechBubble = (x, y) => {
      const phrase = gameState.catchPhrases[Math.floor(Math.random() * gameState.catchPhrases.length)]
      gameState.speechBubbles.push({
        x: x, // Используем точную позицию персонажа
        y: y - 80, // Поднимаем облачко выше
        text: phrase,
        life: 1.0,
        size: 0
      })
    }

    const createThankYouBubble = (x, y) => {
      gameState.speechBubbles.push({
        x: x, // Используем точную позицию персонажа
        y: y - 80, // Поднимаем облачко выше
        text: "Спасибо!",
        life: 1.0,
        size: 0
      })
    }

    const updateCatchEffects = (p) => {
      // Обновляем эффекты ловли только если игра запущена
      if (gameState.gameRunning) {
        gameState.catchEffects = gameState.catchEffects.filter(effect => {
        effect.life -= 0.05
        effect.size += 2
        
        // Рисуем эффект
        p.push()
        p.translate(effect.x, effect.y)
        p.noStroke()
        p.fill(255, 235, 59, effect.life * 255)
        p.ellipse(0, 0, effect.size)
        p.fill(255, 152, 0, effect.life * 200)
        p.ellipse(0, 0, effect.size * 0.7)
        p.pop()
        
        return effect.life > 0
      })

      // Обновляем облачки с фразами
      gameState.speechBubbles = gameState.speechBubbles.filter(bubble => {
        bubble.life -= 0.02
        // Отключаем анимацию роста размера - облачко остается в центре
        // bubble.size += 1
        
        // Рисуем облачко
        p.push()
        p.translate(bubble.x, bubble.y)
        p.noStroke()
        
        // Создаем HTML элемент только если его еще нет
        if (!bubble.htmlElement) {
          bubble.htmlElement = document.createElement('div')
          bubble.htmlElement.className = 'speech-bubble'
          bubble.htmlElement.textContent = bubble.text
          bubble.htmlElement.style.position = 'absolute'
          bubble.htmlElement.style.width = '200px'
          bubble.htmlElement.style.height = '200px'
          bubble.htmlElement.style.backgroundImage = 'url(/assets/costumes/cloud.png)'
          bubble.htmlElement.style.backgroundSize = 'contain'
          bubble.htmlElement.style.backgroundRepeat = 'no-repeat'
          bubble.htmlElement.style.backgroundPosition = 'center'
          bubble.htmlElement.style.display = 'flex'
          bubble.htmlElement.style.alignItems = 'center'
          bubble.htmlElement.style.justifyContent = 'center'
          bubble.htmlElement.style.fontSize = '16px'
          bubble.htmlElement.style.fontWeight = 'bold'
          bubble.htmlElement.style.color = '#000'
          bubble.htmlElement.style.pointerEvents = 'none'
          bubble.htmlElement.style.zIndex = '1000'
          
          // Добавляем элемент в DOM
          document.body.appendChild(bubble.htmlElement)
        }
        
        // Обновляем позицию и прозрачность
        bubble.htmlElement.style.left = (bubble.x - 100) + 'px'
        bubble.htmlElement.style.top = (bubble.y - 100) + 'px'
        bubble.htmlElement.style.opacity = bubble.life
        
        // Удаляем HTML элемент если жизнь закончилась
        if (bubble.life <= 0 && bubble.htmlElement && bubble.htmlElement.parentNode) {
          bubble.htmlElement.parentNode.removeChild(bubble.htmlElement)
        }
        
        p.pop()
        
        return bubble.life > 0
      })

      // Обновляем пропущенные персонажи - красный крестик
      gameState.missedCharacters = gameState.missedCharacters.filter(missed => {
        missed.life -= 0.03
        missed.size += 3
        
        // Рисуем красный крестик
        p.push()
        p.translate(missed.x, missed.y)
        p.stroke(255, 0, 0, missed.life * 255)
        p.strokeWeight(6)
        p.line(-missed.size, -missed.size, missed.size, missed.size)
        p.line(missed.size, -missed.size, -missed.size, missed.size)
        p.pop()
        
        return missed.life > 0
        })
      }
    }

    const drawGameUI = (p) => {
      // Устанавливаем шрифт BIPS
      if (gameState.bipsFont) {
        p.textFont(gameState.bipsFont)
      }
      
      // Логотип искателей - смещен ниже для отступа сверху
      if (gameState.logoImage) {
        p.push()
        p.translate(p.width / 2, 150) // Смещен ниже для отступа сверху
        
        // Основной логотип без тени
        p.noTint()
        p.image(gameState.logoImage, 0, 0, 228, 214)
        
        p.pop()
      }
      
      // Только время по центру экрана
      if (gameState.gameRunning) {
        // Пульсирующий эффект за 10 секунд
        const timeLeft = gameState.timeLeft
        let pulseScale = 1
        let textColor = [255, 255, 0] // Желтый цвет
        
        if (timeLeft <= 10) {
          // Пульсация за последние 10 секунд
          const pulseIntensity = (10 - timeLeft) / 10 // От 0 до 1
          pulseScale = 1 + Math.sin(Date.now() * 0.01) * 0.3 * pulseIntensity
          
          // Меняем цвет на красный при приближении к концу
          if (timeLeft <= 5) {
            textColor = [255, 100, 100] // Красный
          } else if (timeLeft <= 7) {
            textColor = [255, 200, 100] // Оранжевый
          }
        }
        
        // Текст "Ты поймал X искателей" - ближе к логотипу
        p.push()
        p.translate(p.width / 2, 280) // Ближе к логотипу
        
        // Тень для текста
        p.fill(0, 0, 0, 150)
        p.textSize(24)
        p.textAlign(p.CENTER, p.CENTER)
        p.text(`Ты поймал ${gameState.score} искателей`, 2, 2)
        
        // Основной текст
        p.fill(255, 255, 255) // Белый цвет
        p.textSize(24)
        p.textAlign(p.CENTER, p.CENTER)
        p.text(`Ты поймал ${gameState.score} искателей`, 0, 0)
        
        p.pop()
        
        // Таймер - ближе к счетчику
        p.push()
        p.translate(p.width / 2, 350) // Ближе к счетчику
        p.scale(pulseScale)
        
        // Тень для текста
        p.fill(0, 0, 0, 100)
        p.textSize(48)
        p.textAlign(p.CENTER, p.CENTER)
        p.text(formatTime(timeLeft), 2, 2)
        
        // Основной текст
        p.fill(textColor[0], textColor[1], textColor[2])
        p.textSize(48)
        p.textAlign(p.CENTER, p.CENTER)
        p.text(formatTime(timeLeft), 0, 0)
        
        p.pop()
        
        // Отображаем жизни в режиме 5-6 лет
        if (gameState.isAdvancedMode) {
          p.push()
          p.translate(p.width / 2, 400) // Под таймером
          
          // Тень для текста
          p.fill(0, 0, 0, 100)
          p.textSize(20)
          p.textAlign(p.CENTER, p.CENTER)
          p.text('Жизни:', 2, 2)
          
          // Основной текст
          p.fill(255, 255, 255) // Белый цвет
          p.textSize(20)
          p.textAlign(p.CENTER, p.CENTER)
          p.text('Жизни:', 0, 0)
          
          // Рисуем сердечки
          const heartSize = 30
          const heartSpacing = 40
          const startX = -(gameState.lives * heartSpacing) / 2
          
          for (let i = 0; i < 3; i++) {
            const heartX = startX + i * heartSpacing
            const heartY = 30
            
            if (i < gameState.lives) {
              // Полное сердце
              p.fill(255, 100, 100) // Красный цвет
            } else {
              // Пустое сердце
              p.fill(100, 100, 100) // Серый цвет
            }
            
            // Рисуем сердце
            p.push()
            p.translate(heartX, heartY)
            p.scale(heartSize / 20)
            drawHeart(p)
            p.pop()
          }
          
          p.pop()
        }
      } else {
        // Показываем "Готов к запуску" если игра не запущена
        p.fill(255, 255, 255)
        p.textSize(32)
        p.textAlign(p.CENTER, p.CENTER)
        p.text(`Готов к запуску`, p.width / 2, p.height / 2)
      }
    }

    const formatTime = (seconds) => {
      const mins = Math.floor(seconds / 60)
      const secs = seconds % 60
      return `${mins}:${secs.toString().padStart(2, '0')}`
    }

    const drawHeart = (p) => {
      p.beginShape()
      p.vertex(0, 0)
      p.bezierVertex(-10, -10, -20, -5, -20, 5)
      p.bezierVertex(-20, 15, -10, 20, 0, 25)
      p.bezierVertex(10, 20, 20, 15, 20, 5)
      p.bezierVertex(20, -5, 10, -10, 0, 0)
      p.endShape(p.CLOSE)
    }

    const startConfetti = () => {
      // Создаем конфетти элементы
      const colors = ['#ff6b6b', '#4ecdc4', '#45b7d1', '#96ceb4', '#feca57', '#ff9ff3', '#54a0ff']
      const confettiCount = 100
      
      for (let i = 0; i < confettiCount; i++) {
        const confetti = document.createElement('div')
        confetti.style.position = 'fixed'
        confetti.style.width = '10px'
        confetti.style.height = '10px'
        confetti.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)]
        confetti.style.left = Math.random() * window.innerWidth + 'px'
        confetti.style.top = '-10px'
        confetti.style.borderRadius = '50%'
        confetti.style.pointerEvents = 'none'
        confetti.style.zIndex = '9999'
        confetti.style.animation = `confetti-fall ${2 + Math.random() * 3}s linear forwards`
        
        document.body.appendChild(confetti)
        
        // Удаляем конфетти после анимации
        setTimeout(() => {
          if (confetti.parentNode) {
            confetti.parentNode.removeChild(confetti)
          }
        }, 5000)
      }
    }

    const endGame = () => {
      gameState.gameRunning = false
      
      // Останавливаем фоновую музыку
      if (gameState.sounds.bgMusic) {
        gameState.sounds.bgMusic.pause()
        gameState.sounds.bgMusic.currentTime = 0
      }
      
      // Удаляем все HTML элементы облачков перед показом результатов
      const speechElements = document.querySelectorAll('.speech-bubble')
      speechElements.forEach(element => {
        if (element.parentNode) {
          element.parentNode.removeChild(element)
        }
      })
      
      // Очищаем массив облачков
      gameState.speechBubbles = []
      
      // Воспроизводим звук результатов
      if (gameState.sounds.resultsSound) {
        gameState.sounds.resultsSound.currentTime = 0 // Сбрасываем на начало
        gameState.sounds.resultsSound.play().catch(e => console.log('Не удалось воспроизвести звук результатов:', e))
      }
      
      // Запускаем конфетти
      startConfetti()
      
      if (props.onGameEnd) {
        props.onGameEnd(gameState.score)
      }
    }

    // Watcher для gameStarted prop
    watch(() => props.gameStarted, (newValue) => {
      if (newValue && gameState) {
        gameState.gameRunning = true
        gameState.timerWarningPlayed = false // Сбрасываем флаг предупреждения
        console.log('Игра запущена!')
        
        // Запускаем фоновую музыку
        if (gameState.sounds.bgMusic) {
          gameState.sounds.bgMusic.play().catch(e => console.log('Не удалось воспроизвести фоновую музыку:', e))
        }
      }
    })

    onMounted(() => {
      p5Instance = new p5(sketch)
    })

    onUnmounted(() => {
      if (p5Instance) {
        p5Instance.remove()
      }
    })

    return {
      gameContainer
    }
  }
}
</script>

<style scoped>
.p5-game-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}
</style>
