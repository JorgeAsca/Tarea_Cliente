<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';

const canvasRef = ref<HTMLCanvasElement | null>(null);
const amplitude = ref(50);
const frequency = ref(0.02);
let offset = 0;
let animationId: number;

const draw = () => {
  const canvas = canvasRef.value;
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  if (!ctx) return;

  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.beginPath();
  ctx.lineWidth = 3;

  // Gradiente Neón
  const gradient = ctx.createLinearGradient(0, 0, canvas.width, 0);
  gradient.addColorStop(0, '#00ff00');
  gradient.addColorStop(1, '#0088ff');
  ctx.strokeStyle = gradient;

  for (let x = 0; x < canvas.width; x++) {
    // Fórmula: y = centro + sin(x * freq + offset) * amp
    const y = (canvas.height / 2) + Math.sin(x * frequency.value + offset) * amplitude.value;
    x === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  }

  ctx.stroke();
  offset -= 0.1; // Velocidad
  animationId = requestAnimationFrame(draw);
};

onMounted(() => draw());
onUnmounted(() => cancelAnimationFrame(animationId)); // Importante para Actividad 5
</script>

<template>
  <div class="monitor">
    <canvas ref="canvasRef" width="400" height="200"></canvas>
    <div class="controls">
      <input type="range" v-model.number="amplitude" min="10" max="100"> <input type="range" v-model.number="frequency" min="0.01" max="0.1" step="0.01"> </div>
  </div>
</template>
