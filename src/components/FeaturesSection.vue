<script setup>
import { ref } from 'vue'
import FeatureCard from './FeatureCard.vue'

const features = ref([
  {
    icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4',
    title: 'Gestión de Tareas',
    description: 'Crea, organiza y prioriza tus tareas académicas de forma sencilla e intuitiva.'
  },
  {
    icon: 'M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z',
    title: 'Colaboración',
    description: 'Trabaja en equipo con tus compañeros en proyectos y asignaciones grupales.'
  },
  {
    icon: 'M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z',
    title: 'Seguimiento',
    description: 'Visualiza tu progreso académico con estadísticas claras y motivadoras.'
  }
])
</script>

<template>
  <section id="caracteristicas" class="features">
    <div class="features__container container">
      <h2 class="features__title">Características</h2>
      <p class="features__subtitle">
        Todo lo que necesitas para gestionar tu vida académica en un solo lugar.
      </p>
      <div class="features__grid">
        <FeatureCard
          v-for="(feature, index) in features"
          :key="index"
          :icon="feature.icon"
          :title="feature.title"
          :description="feature.description"
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
@import '../variables.css';

.features {
  padding: 5rem 0;
}

.features__title {
  text-align: center;
  font-size: 2rem;
  color: var(--color-text);
  margin-bottom: 0.75rem;
}

.features__subtitle {
  text-align: center;
  color: var(--color-text-light);
  font-size: 1.1rem;
  margin-bottom: 3rem;
  max-width: 500px;
  margin-left: auto;
  margin-right: auto;
}

.features__grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .features__grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
  }

  .features__title {
    font-size: 2.25rem;
  }
}
</style>
