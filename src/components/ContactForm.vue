<script setup>
import { ref } from 'vue'

const formData = ref({
  nombre: '',
  email: '',
  asunto: '',
  mensaje: ''
})

const errors = ref({})
const submitted = ref(false)
const success = ref(false)

const validate = () => {
  const newErrors = {}

  if (!formData.value.nombre || formData.value.nombre.trim().length < 3) {
    newErrors.nombre = 'El nombre debe tener al menos 3 caracteres.'
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!formData.value.email || !emailRegex.test(formData.value.email)) {
    newErrors.email = 'Ingresa un correo electrónico válido.'
  }

  if (!formData.value.asunto || formData.value.asunto.trim().length === 0) {
    newErrors.asunto = 'El asunto es obligatorio.'
  }

  if (!formData.value.mensaje || formData.value.mensaje.trim().length < 10) {
    newErrors.mensaje = 'El mensaje debe tener al menos 10 caracteres.'
  }

  return newErrors
}

const handleSubmit = () => {
  submitted.value = true
  success.value = false
  errors.value = validate()

  if (Object.keys(errors.value).length === 0) {
    success.value = true
    formData.value = { nombre: '', email: '', asunto: '', mensaje: '' }
    submitted.value = false
  }
}
</script>

<template>
  <section id="contacto" class="contact">
    <div class="contact__container container">
      <h2 class="contact__title">Contáctanos</h2>
      <p class="contact__subtitle">
        ¿Tienes preguntas o sugerencias? Nos encantaría saber de ti.
      </p>

      <div v-if="success" class="contact__success" role="status">
        ¡Mensaje enviado exitosamente! Te responderemos pronto.
      </div>

      <form class="contact__form" @submit.prevent="handleSubmit" novalidate>
        <div class="form-group">
          <label for="nombre">Nombre</label>
          <input
            id="nombre"
            v-model="formData.nombre"
            type="text"
            placeholder="Tu nombre completo"
            aria-required="true"
            :aria-invalid="!!errors.nombre"
          />
          <span v-if="errors.nombre" class="form-error" role="alert">
            {{ errors.nombre }}
          </span>
        </div>

        <div class="form-group">
          <label for="email">Email</label>
          <input
            id="email"
            v-model="formData.email"
            type="email"
            placeholder="tu@email.com"
            aria-required="true"
            :aria-invalid="!!errors.email"
          />
          <span v-if="errors.email" class="form-error" role="alert">
            {{ errors.email }}
          </span>
        </div>

        <div class="form-group">
          <label for="asunto">Asunto</label>
          <input
            id="asunto"
            v-model="formData.asunto"
            type="text"
            placeholder="Asunto del mensaje"
            aria-required="true"
            :aria-invalid="!!errors.asunto"
          />
          <span v-if="errors.asunto" class="form-error" role="alert">
            {{ errors.asunto }}
          </span>
        </div>

        <div class="form-group">
          <label for="mensaje">Mensaje</label>
          <textarea
            id="mensaje"
            v-model="formData.mensaje"
            rows="5"
            placeholder="Escribe tu mensaje aquí..."
            aria-required="true"
            :aria-invalid="!!errors.mensaje"
          ></textarea>
          <span v-if="errors.mensaje" class="form-error" role="alert">
            {{ errors.mensaje }}
          </span>
        </div>

        <button type="submit" class="contact__submit">Enviar Mensaje</button>
      </form>
    </div>
  </section>
</template>

<style scoped>
@import '../variables.css';

.contact {
  padding: 5rem 0;
  background-color: var(--color-white);
}

.contact__title {
  text-align: center;
  font-size: 2rem;
  color: var(--color-text);
  margin-bottom: 0.75rem;
}

.contact__subtitle {
  text-align: center;
  color: var(--color-text-light);
  font-size: 1.1rem;
  margin-bottom: 2.5rem;
}

.contact__success {
  max-width: 600px;
  margin: 0 auto 2rem;
  padding: 1rem 1.5rem;
  background-color: rgba(0, 184, 148, 0.1);
  color: var(--color-success);
  border-radius: var(--radius-sm);
  text-align: center;
  font-weight: 500;
}

.contact__form {
  max-width: 600px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.form-group label {
  font-weight: 500;
  font-size: 0.95rem;
  color: var(--color-text);
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 1.5px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: 1rem;
  color: var(--color-text);
  background-color: var(--color-bg);
  transition: var(--transition);
  outline: none;
}

.form-group input:focus,
.form-group textarea:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(108, 92, 231, 0.15);
}

.form-group input[aria-invalid="true"],
.form-group textarea[aria-invalid="true"] {
  border-color: var(--color-error);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.form-error {
  color: var(--color-error);
  font-size: 0.85rem;
  font-weight: 500;
}

.contact__submit {
  background-color: var(--color-primary);
  color: var(--color-white);
  padding: 0.875rem 2rem;
  border: none;
  border-radius: var(--radius-sm);
  font-size: 1.05rem;
  font-weight: 600;
  transition: var(--transition);
  width: 100%;
}

.contact__submit:hover {
  background-color: var(--color-primary-light);
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
}

@media (min-width: 768px) {
  .contact__title {
    font-size: 2.25rem;
  }
}
</style>
