<template>
  <div class="container">
    <h1>إذاعة القرآن الكريم</h1>
    <QuranPlayer />
  </div>
</template>

<script setup>
import QuranPlayer from './components/QuranPlayer.vue'
</script>

<style>
body {
  margin: 0;
  padding: 0;
  min-height: 100vh;
  background-image: url('./assets/background.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  background-attachment: fixed;
}

.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  text-align: center;
}

h1 {
  font-family: 'Traditional Arabic', serif;
  color: #ffffff;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}
</style>
