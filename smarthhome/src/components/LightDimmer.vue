<script setup lang="ts">
import { ref } from 'vue';

// Vinculamos el valor mediante un v-model de tipo number
const intensity = ref<number>(50);
</script>

<template>
  <div class="dimmer-container">
    <input
      type="range"
      v-model.number="intensity"
      min="0"
      max="100"
    />
    <div
      class="bulb"
      :style="{
        transform: `scale(${0.5 + intensity / 100})`,
        filter: `drop-shadow(0 0 ${intensity / 4}px yellow)`
      }"
    >
      💡
    </div>
    <span>{{ intensity }}%</span>
  </div>
</template>

<style scoped>
.dimmer-container {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px;
}

.bulb {
  font-size: 3rem;
  transition: transform 0.2s ease, filter 0.2s ease; /* Suavizamos la reacción */
  display: inline-block;
}
</style>
