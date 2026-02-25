<script setup lang="ts">
import { ref } from 'vue';

const isSyncing = ref<boolean>(false);

const startSync = () => {
  isSyncing.value = true;
  // Usamos un setTimeout para detener la animación tras 3 segundos
  setTimeout(() => {
    isSyncing.value = false;
  }, 3000);
};
</script>

<template>
  <div class="sync-container">
    <div class="icon" :class="{ 'rotate-animation': isSyncing }">
      🔄
    </div>
    <button @click="startSync" :disabled="isSyncing">
      {{ isSyncing ? 'Sincronizando...' : 'Sincronizar' }}
    </button>
  </div>
</template>

<style scoped>
.sync-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
}

.icon {
  font-size: 2.5rem;
}

/* Requisito: Animación con @keyframes llamada rotate  */
@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.rotate-animation {
  /* animation-iteration-count: infinite mientras esté cargando  */
  animation: rotate 1s linear infinite;
}
</style>
