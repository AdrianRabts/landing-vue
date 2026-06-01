<script setup>
import { ref } from 'vue'

const isOpen = ref(false)

const toggleMenu = () => {
  isOpen.value = !isOpen.value
}

const closeMenu = () => {
  isOpen.value = false
}
</script>

<template>
  <header class="navbar">
    <nav class="navbar__container container">
      <a href="#inicio" class="navbar__logo" aria-label="UnemiSync inicio">
        <svg width="24" height="24" viewBox="0 0 32 32" aria-hidden="true">
          <circle cx="16" cy="16" r="16" fill="var(--color-primary)" />
          <path d="M9 16l5 5 9-9" stroke="white" stroke-width="3" fill="none" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
        <span>UnemiSync</span>
      </a>

      <button
        class="navbar__toggle"
        :class="{ active: isOpen }"
        aria-label="Abrir menú de navegación"
        @click="toggleMenu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <ul class="navbar__menu" :class="{ open: isOpen }">
        <li><a href="#inicio" @click="closeMenu">Inicio</a></li>
        <li><a href="#caracteristicas" @click="closeMenu">Características</a></li>
        <li><a href="#contacto" @click="closeMenu">Contacto</a></li>
        <li>
          <a href="#contacto" class="navbar__cta" @click="closeMenu">Comenzar</a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
@import '../variables.css';

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background-color: var(--color-white);
  box-shadow: var(--shadow-sm);
  z-index: 1000;
}

.navbar__container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 70px;
}

.navbar__logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-primary);
  transition: var(--transition);
}

.navbar__logo:hover {
  opacity: 0.8;
}

.navbar__toggle {
  display: flex;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  padding: 0.5rem;
  cursor: pointer;
}

.navbar__toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background-color: var(--color-text);
  transition: var(--transition);
  border-radius: 2px;
}

.navbar__toggle.active span:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.navbar__toggle.active span:nth-child(2) {
  opacity: 0;
}

.navbar__toggle.active span:nth-child(3) {
  transform: rotate(-45deg) translate(5px, -5px);
}

.navbar__menu {
  display: none;
  list-style: none;
  flex-direction: column;
  position: absolute;
  top: 70px;
  left: 0;
  right: 0;
  background-color: var(--color-white);
  box-shadow: var(--shadow-md);
  padding: 1rem 1.5rem;
  gap: 0.5rem;
}

.navbar__menu.open {
  display: flex;
}

.navbar__menu li a {
  display: block;
  padding: 0.75rem 0;
  color: var(--color-text);
  font-weight: 500;
  transition: var(--transition);
}

.navbar__menu li a:hover {
  color: var(--color-primary);
}

.navbar__cta {
  display: inline-block;
  background-color: var(--color-primary);
  color: var(--color-white) !important;
  padding: 0.6rem 1.5rem !important;
  border-radius: var(--radius-sm);
  font-weight: 600;
  transition: var(--transition);
  text-align: center;
}

.navbar__cta:hover {
  background-color: var(--color-primary-light);
  transform: translateY(-1px);
}

@media (min-width: 768px) {
  .navbar__toggle {
    display: none;
  }

  .navbar__menu {
    display: flex;
    flex-direction: row;
    position: static;
    box-shadow: none;
    padding: 0;
    align-items: center;
    gap: 2rem;
    background: transparent;
  }

  .navbar__menu li a {
    padding: 0.5rem 0;
  }
}
</style>
