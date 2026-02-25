<script setup lang="ts">
import { ref } from 'vue';

const isActive = ref<boolean>(false);

const triggerAlarm = () => {
  isActive.value = true;
  // Resetear la animación al terminar (ej. 4 segundos)
  setTimeout(() => isActive.value = false, 4000);
};
</script>

<template>
  <div class="security-container">
    <button @click="triggerAlarm">Test Alarma</button>

    <div class="drone" :class="{ 'moving-drone': isActive }">
      🛸
    </div>

    <svg class="path-guide" width="300" height="100">
      <path d="M 10 80 Q 150 10 290 80" fill="transparent" stroke="#ddd" stroke-dasharray="5,5" />
    </svg>
  </div>
</template>

<style scoped>
.security-container {
  position: relative;
  height: 150px;
  width: 320px;
  border: 1px dashed #ccc;
  overflow: hidden;
}

.drone {
  font-size: 1.5rem;
  position: absolute;
  offset-path: path('M 10 80 Q 150 10 290 80'); /* Definimos trayectoria curva */
  offset-distance: 0%;
  visibility: hidden;
}

/* La animación se ejecuta añadiendo la clase dinámicamente */
.moving-drone {
  visibility: visible;
  animation: inspect 4s ease-in-out forwards;
}

@keyframes inspect {
  0% { offset-distance: 0%; }
  100% { offset-distance: 100%; } /* Animamos de 0% a 100%  */
}

.path-guide {
  position: absolute;
  top: 0;
  left: 0;
  z-index: -1;
}
</style>
