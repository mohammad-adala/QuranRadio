<template>
  <div class="player-container" :class="{ 'loading': isLoading }">
    <div v-if="isLoading" class="loading-overlay">
      <div class="spinner"></div>
      <p>جاري التحميل...</p>
    </div>
    
    <div class="surah-info">
      <h2>إذاعة القرآن الكريم</h2>
      <select 
        v-model="selectedReciterId" 
        @change="changeReciter" 
        class="reciter-select"
        :disabled="isLoading"
      >
        <option v-for="reciter in reciters" :key="reciter.id" :value="reciter.id">
          {{ reciter.name }}
        </option>
      </select>
    </div>

    <div class="controls">
      <button @click="togglePlay" class="play-btn" :disabled="isLoading">
        {{ isPlaying ? '⏸️' : '▶️' }}
      </button>
    </div>

    <div class="progress-container">
      <div class="volume-control">
        <span>🔊</span>
        <input 
          type="range" 
          min="0" 
          max="1" 
          step="0.1" 
          v-model="volume"
          @input="updateVolume"
          :disabled="isLoading"
        />
      </div>
    </div>

    <audio
      ref="audioPlayer"
      :src="currentReciterUrl"
      @playing="onPlaying"
      @pause="onPause"
      @error="onError"
      @canplay="onCanPlay"
      @waiting="onWaiting"
      autoplay
    ></audio>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import radioList from '../assets/list.json'

const reciters = radioList.radios
const audioPlayer = ref(null)
const isPlaying = ref(false)
const isLoading = ref(true)
const volume = ref(1)
const selectedReciterId = ref(58)

const currentReciterUrl = computed(() => {
  const reciter = reciters.find(r => r.id === selectedReciterId.value)
  return reciter ? reciter.url : ''
})

const changeReciter = () => {
  isLoading.value = true
  if (isPlaying.value) {
    audioPlayer.value.play().catch(error => {
      console.warn('Playback was prevented:', error)
    })
  }
}

const togglePlay = () => {
  if (isPlaying.value) {
    audioPlayer.value.pause()
  } else {
    audioPlayer.value.play()
  }
}

const updateVolume = () => {
  if (audioPlayer.value) {
    audioPlayer.value.volume = volume.value
  }
}

const onPlaying = () => {
  isPlaying.value = true
  isLoading.value = false
}

const onPause = () => {
  isPlaying.value = false
}

const onError = (error) => {
  console.error('Audio Error:', error)
  isPlaying.value = false
  isLoading.value = false
}

const onCanPlay = () => {
  isLoading.value = false
}

const onWaiting = () => {
  isLoading.value = true
}

onMounted(() => {
  isLoading.value = true
  audioPlayer.value.play().catch(error => {
    console.warn('Autoplay was prevented:', error)
    isLoading.value = false
  })
})
</script>

<style scoped>
.player-container {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 8px 32px rgba(31, 38, 135, 0.37);
  max-width: 400px;
  margin: 0 auto;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.18);
  transform: translateY(0);
  transition: all 0.3s ease;
}

.player-container:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 40px rgba(31, 38, 135, 0.47);
  border: 1px solid rgba(255, 255, 255, 0.28);
}

.surah-info {
  margin-bottom: 30px;
  text-align: center;
}

.surah-info h2 {
  color: #ffffff;
  margin-bottom: 10px;
  font-size: 1.8em;
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.surah-info p {
  color: #ffffff;
  margin: 0;
  font-size: 1.2em;
  font-weight: 500;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

.controls {
  display: flex;
  justify-content: center;
  margin-bottom: 25px;
}

.play-btn {
  width: 70px;
  height: 70px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.18);
  cursor: pointer;
  font-size: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  backdrop-filter: blur(4px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.play-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
}

.play-btn:active {
  transform: scale(0.95);
}

.volume-control {
  display: flex;
  align-items: center;
  gap: 15px;
  justify-content: center;
  padding: 15px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  margin: 0 20px;
  backdrop-filter: blur(4px);
  border: 1px solid rgba(255, 255, 255, 0.18);
}

.volume-control span {
  font-size: 24px;
  color: #ffffff;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

.volume-control input[type="range"] {
  width: 120px;
  height: 4px;
  -webkit-appearance: none;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 2px;
  outline: none;
}

.volume-control input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 18px;
  height: 18px;
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
  transition: all 0.2s ease;
}

.volume-control input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.1);
  box-shadow: 0 3px 8px rgba(0, 0, 0, 0.3);
  background: #ffffff;
}

@media (max-width: 480px) {
  .player-container {
    margin: 10px;
    padding: 20px;
  }

  .surah-info h2 {
    font-size: 1.5em;
  }

  .surah-info p {
    font-size: 1.1em;
  }

  .play-btn {
    width: 60px;
    height: 60px;
    font-size: 24px;
  }
}

.reciter-select {
  width: 80%;
  padding: 10px;
  margin: 10px 0;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: white;
  font-size: 1em;
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
  cursor: pointer;
  direction: rtl;
}

.reciter-select option {
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 10px;
}

.reciter-select:focus {
  outline: none;
  border-color: rgba(255, 255, 255, 0.4);
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border-radius: 20px;
  backdrop-filter: blur(4px);
  z-index: 10;
}

.loading-overlay p {
  color: white;
  margin-top: 15px;
  font-size: 1.1em;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid rgba(255, 255, 255, 0.3);
  border-radius: 50%;
  border-top-color: white;
  animation: spin 1s ease-in-out infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.loading {
  position: relative;
  pointer-events: none;
}

.loading * {
  opacity: 0.7;
}

.loading-overlay * {
  opacity: 1;
}

/* Make sure player-container has position relative */
.player-container {
  position: relative;
  /* ... other existing styles ... */
}

/* Update disabled states */
button:disabled,
select:disabled,
input:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style> 