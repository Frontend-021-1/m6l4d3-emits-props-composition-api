<script setup>
import { ref, defineEmits, defineProps } from 'vue'

const email = ref('')
const mensaje = ref('')

const emit = defineEmits({
  // Validación de eventos personalizados (payload)
  'enviar-mensaje': ({ email, mensaje }) => {
    if (email && mensaje.length >= 10 && email.includes('@')) {
      return true
    }
    console.warn('Datos del evento "enviar-mensaje" inválidos')
    return false
  }
})
const props = defineProps({
  buttonStatus: {
    type: Object,
    default: { text: 'Enviar', loading: false }
  }
})

const handleSubmit = () => {
  emit('enviar-mensaje', { email: email.value, mensaje: mensaje.value })
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <h2>Formulario de contacto</h2>
    <div class="mb-3">
      <label for="email" class="form-label">Email</label>
      <input type="email" class="form-control" id="email" v-model="email">
    </div>
    <div class="mb-3">
      <label for="mensaje" class="form-label">Mensaje</label>
      <textarea class="form-control" id="mensaje" v-model="mensaje"></textarea>
    </div>
    <button class="btn btn-primary" type="submit" :disabled="buttonStatus.loading">
      <div class="spinner-border spinner-border-sm" role="status" v-if="buttonStatus.loading">
        <span class="visually-hidden">Loading...</span>
      </div>
      {{ buttonStatus.text }}
    </button>
  </form>
</template>

<style scoped>
/* scoped styles here */
</style>