<script setup>
</script>

<template>
  <footer class="footer">
    <div class="footer__container container">
      <div class="footer__brand">
        <a href="#inicio" class="footer__logo" aria-label="UnemiSync inicio">
          <svg width="20" height="20" viewBox="0 0 32 32" aria-hidden="true">
            <circle cx="16" cy="16" r="16" fill="var(--color-primary-light)" />
            <path d="M9 16l5 5 9-9" stroke="white" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span>UnemiSync</span>
        </a>
      </div>
      <nav class="footer__links" aria-label="Enlaces del pie de página">
        <a href="#inicio">Inicio</a>
        <a href="#caracteristicas">Características</a>
        <a href="#contacto">Contacto</a>
      </nav>
      <p class="footer__copy">© 2025 UnemiSync. Todos los derechos reservados.</p>
    </div>
  </footer>
</template>

<style scoped>
@import '../variables.css';

.footer {
  background-color: var(--color-text);
  color: var(--color-white);
  padding: 3rem 0 2rem;
}

.footer__container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  text-align: center;
}

.footer__logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--color-white);
  transition: var(--transition);
}

.footer__logo:hover {
  opacity: 0.8;
}

.footer__links {
  display: flex;
  gap: 2rem;
}

.footer__links a {
  color: var(--color-border);
  font-size: 0.95rem;
  transition: var(--transition);
}

.footer__links a:hover {
  color: var(--color-white);
}

.footer__copy {
  color: var(--color-text-light);
  font-size: 0.85rem;
  margin-top: 0.5rem;
}

@media (min-width: 768px) {
  .footer__container {
    flex-direction: row;
    justify-content: space-between;
    text-align: left;
  }

  .footer__copy {
    margin-top: 0;
  }
}
</style>
