<script setup lang="ts">
import { ref } from 'vue';
const isNight = ref<boolean>(false); //
</script>

<template>
  <div class="container" :class="{ 'is-night': isNight }" @click="isNight = !isNight">
    <div class="toggle-track">
      <div class="toggle-handle"></div>
    </div>
  </div>
</template>

<style scoped>
.toggle-track {
  width: 80px;
  height: 40px;
  background-color: #87ceeb; /* Azul claro  */
  border-radius: 20px;
  position: relative;
  cursor: pointer;
  transition: background-color 0.5s ease; /*  */
}
.is-night .toggle-track {
  background-color: #2c3e50; /* Azul oscuro */
}
.toggle-handle {
  width: 30px;
  height: 30px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 5px;
  left: 5px;
  transition: transform 0.4s cubic-bezier(0.68, -0.55, 0.27, 1.55); /*  */
}
.is-night .toggle-handle {
  transform: translateX(40px); /* Desplazamiento lateral */
}
</style>
