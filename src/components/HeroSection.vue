<script setup>
</script>

<template>
  <section id="inicio" class="hero">
    <div class="hero__container container">
      <div class="hero__content">
        <h1 class="hero__title">Organiza tus tareas universitarias</h1>
        <p class="hero__subtitle">
          Planifica, colabora y alcanza tus metas académicas con UnemiSync.
          La herramienta diseñada para estudiantes.
        </p>
        <a href="#contacto" class="hero__cta">Comenzar ahora</a>
      </div>
      <div class="hero__illustration" aria-hidden="true">
        <svg viewBox="0 0 300 200" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="20" y="30" width="260" height="150" rx="12" fill="var(--color-white)" stroke="var(--color-border)" stroke-width="2" />
          <rect x="35" y="50" width="100" height="8" rx="4" fill="var(--color-primary)" />
          <rect x="35" y="68" width="70" height="6" rx="3" fill="var(--color-border)" />
          <rect x="35" y="90" width="230" height="1" fill="var(--color-border)" />
          <circle cx="50" cy="110" r="8" fill="var(--color-primary-light)" opacity="0.3" />
          <path d="M46 110l3 3 6-6" stroke="var(--color-primary)" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" />
          <rect x="68" y="106" width="120" height="6" rx="3" fill="var(--color-text)" opacity="0.15" />
          <circle cx="50" cy="135" r="8" fill="var(--color-primary-light)" opacity="0.3" />
          <path d="M46 135l3 3 6-6" stroke="var(--color-primary)" stroke-width="2" fill="none" stroke-linecap="round" stroke-linejoin="round" />
          <rect x="68" y="131" width="90" height="6" rx="3" fill="var(--color-text)" opacity="0.15" />
          <circle cx="50" cy="160" r="8" fill="var(--color-secondary)" opacity="0.15" />
          <rect x="68" y="156" width="140" height="6" rx="3" fill="var(--color-text)" opacity="0.1" />
          <rect x="200" y="45" width="65" height="35" rx="8" fill="var(--color-secondary)" opacity="0.1" />
          <rect x="210" y="55" width="20" height="20" rx="4" fill="var(--color-secondary)" opacity="0.4" />
          <rect x="235" y="60" width="20" height="15" rx="4" fill="var(--color-primary)" opacity="0.5" />
          <circle cx="240" cy="130" r="25" fill="none" stroke="var(--color-primary)" stroke-width="3" opacity="0.2" />
          <path d="M240 115 A15 15 0 0 1 255 130" stroke="var(--color-primary)" stroke-width="3" stroke-linecap="round" />
        </svg>
      </div>
    </div>
  </section>
</template>

<style scoped>
@import '../variables.css';

.hero {
  padding: 7rem 0 4rem;
  min-height: 100vh;
  display: flex;
  align-items: center;
}

.hero__container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3rem;
  text-align: center;
}

.hero__content {
  max-width: 600px;
}

.hero__title {
  font-size: 2.25rem;
  color: var(--color-text);
  margin-bottom: 1.25rem;
  line-height: 1.15;
}

.hero__subtitle {
  font-size: 1.125rem;
  color: var(--color-text-light);
  margin-bottom: 2rem;
  line-height: 1.7;
}

.hero__cta {
  display: inline-block;
  background-color: var(--color-primary);
  color: var(--color-white);
  padding: 0.875rem 2.5rem;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 1.05rem;
  transition: var(--transition);
}

.hero__cta:hover {
  background-color: var(--color-primary-light);
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.hero__illustration {
  width: 100%;
  max-width: 420px;
}

.hero__illustration svg {
  width: 100%;
  height: auto;
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.08));
}

@media (min-width: 768px) {
  .hero__container {
    flex-direction: row;
    text-align: left;
    gap: 4rem;
  }

  .hero__content {
    flex: 1;
  }

  .hero__title {
    font-size: 3rem;
  }

  .hero__illustration {
    flex: 1;
    max-width: 480px;
  }
}
</style>
