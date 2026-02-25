<script setup lang="ts">
import { ref, onMounted } from 'vue';
import gsap from 'gsap';

const props = defineProps<{
  title: string;
  icon: string;
  description: string;
}>();

const cardRef = ref<HTMLElement | null>(null);

onMounted(() => {
  if (!cardRef.value) return;

  // Configuración del Intersection Observer
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        // Animación de GSAP: aparece desde abajo, con rotación y opacidad
        gsap.from(cardRef.value, {
          duration: 1.2,
          y: 50,
          rotation: 5,
          opacity: 0,
          ease: "back.out(1.7)",
          stagger: 0.2 // Escalonamiento si hay varias
        });

        // Dejar de observar una vez ejecutada la animación
        observer.unobserve(entry.target);
      }
    });
  }, { threshold: 0.2 }); // Se activa al 20% de visibilidad

  observer.observe(cardRef.value);
});
</script>

<template>
  <div ref="cardRef" class="feature-card">
    <div class="feature-icon">{{ icon }}</div>
    <h4>{{ title }}</h4>
    <p>{{ description }}</p>
  </div>
</template>

<style scoped>
.feature-card {
  background: white;
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.08);
  text-align: center;
  border: 1px solid #eee;
}

.feature-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

h4 {
  margin: 10px 0;
  color: #2c3e50;
}

p {
  color: #7f8c8d;
  font-size: 0.9rem;
  line-height: 1.5;
}
</style>
