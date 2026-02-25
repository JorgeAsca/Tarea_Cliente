<script setup lang="ts">
import { ref } from 'vue';
type WeatherMode = 'sunny' | 'windy' | 'stormy';
const isWindy = ref<boolean>(true);
</script>

<template>
  <div class="weather-widget">
    <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg"> <g class="sun-rays"> <line v-for="n in 8" :key="n" x1="100" y1="30" x2="100" y2="50"
              stroke="gold" stroke-width="4" :style="{ transform: `rotate(${n * 45}deg)`, transformOrigin: '100px 100px' }" />
      </g>
      <circle cx="100" cy="100" r="30" fill="gold" /> <path id="cloud-back" class="cloud slow" d="M50,140 Q70,120 90,140 T130,140" fill="#bdc3c7" /> <path id="cloud-front" :class="{ 'agitated': isWindy }" class="cloud fast" d="M70,150 Q90,130 110,150 T150,150" fill="white" /> </svg>
  </div>
</template>

<style scoped>
.sun-rays {
  animation: draw-rays 2s ease-out forwards;
  stroke-dasharray: 20;
  stroke-dashoffset: 20;
}
@keyframes draw-rays {
  to { stroke-dashoffset: 0; }
}
.cloud {
  transition: transform 0.5s;
}
.fast { animation: drift 3s ease-in-out infinite alternate; }
.slow { animation: drift 6s ease-in-out infinite alternate; }

@keyframes drift {
  from { transform: translateX(-10px); }
  to { transform: translateX(10px); }
}
</style>
