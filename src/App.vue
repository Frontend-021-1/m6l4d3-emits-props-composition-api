<script setup>
import { ref } from 'vue'
import FormularioContacto from './components/FormularioContacto.vue';

const buttonStatus = ref({ text: 'Enviar', loading: false })

const handleEnviarMensaje = (payload) => {
  console.log('mensaje recibido desde el hijo', payload)
  buttonStatus.value = { text: 'Enviando...', loading: true }

  setTimeout(() => {
    if (!payload.email || !payload.mensaje) {
      console.error('Formulario no enviado, datos incompletos')
    } else if (!payload.email.includes('@')) {
      console.error('Formulario no enviado, email inválido')
    } else if (payload.mensaje.length <= 10) {
      console.error('Formulario no enviado, mensaje muy corto')
    } else {
      console.log('Formulario enviado con éxito')
    }
    buttonStatus.value = { text: 'Enviar', loading: false }
  }, 2000)
}
</script>

<template>
  <main class="container my-5">
    <FormularioContacto @enviar-mensaje="handleEnviarMensaje" :button-status="buttonStatus" />
  </main>
</template>

<style scoped></style>
