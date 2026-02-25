<script setup lang="ts">
// Actividad 1
import NightModeToggle from './components/NightModeToggle.vue'
import LightDimmer from './components/LightDimmer.vue'
import SyncStatus from './components/SyncStatus.vue'
import SecurityAlert from './components/SecurityAlert.vue'
// Actividad 2 y 3
import WeatherWidget from './components/WeatherWidget.vue'
import EnergyMonitor from './components/EnergyMonitor.vue'
// Actividad 4
import FeatureCard from './components/FeatureCard.vue'

const features = [
  { icon: '🔒', title: 'Seguridad Total', description: 'Cámaras y sensores activos 24/7 con IA.' },
  { icon: '💡', title: 'Iluminación Inteligente', description: 'Ahorra energía con escenas automáticas.' },
  { icon: '🌡️', title: 'Climatización', description: 'Tu casa a la temperatura ideal siempre.' }
];
</script>

<template>
  <div class="app-container">
    <header class="hero">
      <div class="header-top">
        <h1>SmartHome <span class="accent">OS</span></h1>
        <NightModeToggle />
      </div>
      <p class="subtitle">Control total de tu hogar en la palma de tu mano.</p>
    </header>

    <section class="features-section">
      <div class="section-header">
        <h2>Servicios Inteligentes</h2>
        <p>Coreografía animada con GSAP e Intersection Observer </p>
      </div>
      <div class="features-grid">
        <FeatureCard
          v-for="(f, index) in features"
          :key="index"
          :icon="f.icon"
          :title="f.title"
          :description="f.description"
        />
      </div>
    </section>

    <div class="dashboard-main">
      <aside class="controls-panel">
        <div class="card">
          <h3>Iluminación</h3>
          <LightDimmer />
        </div>
        <div class="card">
          <h3>Sincronización</h3>
          <SyncStatus />
        </div>
        <div class="card">
          <h3>Dron de Seguridad</h3>
          <SecurityAlert />
        </div>
      </aside>

      <main class="visuals-panel">
        <div class="card">
          <h3>Clima Exterior (SVG Animado)</h3>
          <WeatherWidget />
        </div>
        <div class="card">
          <h3>Consumo Real (API Canvas)</h3>
          <EnergyMonitor />
        </div>
      </main>
    </div>
  </div>
</template>

<style>
:root {
  --primary: #3498db;
  --bg: #f8fafc;
  --text: #1e293b;
}

body {
  margin: 0;
  background-color: var(--bg);
  color: var(--text);
  font-family: 'Inter', sans-serif;
}

.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.accent { color: var(--primary); font-weight: bold; }

.features-section {
  margin: 4rem 0;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.dashboard-main {
  display: grid;
  grid-template-columns: 350px 1fr;
  gap: 2rem;
}

.card {
  background: white;
  border-radius: 20px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
}

.visuals-panel .card {
  height: fit-content;
}

@media (max-width: 900px) {
  .dashboard-main { grid-template-columns: 1fr; }
}
</style>
