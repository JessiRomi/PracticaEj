<script setup lang="ts">
import { ref, computed, watch } from 'vue'

/** Estado del formulario (v-model en los inputs) */
const nombre = ref('')
const email  = ref('')

/** Flag de estado de envío: null | 'ok' | 'error' */
const estado = ref<null | 'ok' | 'error'>(null)

/** Validación básica: ¿hay campos vacíos? (se usa para disabled y mensajes) */
const camposVacios = computed(() => !nombre.value.trim() || !email.value.trim())

/** Acción Enviar (v-on:click) */
function enviar() {
  if (camposVacios.value) {
    estado.value = 'error'
  } else {
    estado.value = 'ok'
  }
}

/** Si el usuario edita, limpiamos el estado de mensaje para no confundir */
watch([nombre, email], () => { estado.value = null })
</script>

<template>
  <form class="space-y-4" @submit.prevent>
    <!-- Nombre -->
    <div>
      <label for="nombre" class="block text-sm font-medium text-neutral-700">Nombre</label>
      <input
        id="nombre"
        type="text"
        v-model="nombre"
        class="mt-1 w-full rounded-lg border border-neutral-300 px-3 py-2
               focus:outline-none focus:ring-2 focus:ring-neutral-800"
        placeholder="Tu nombre"
      />
    </div>

    <!-- Email -->
    <div>
      <label for="email" class="block text-sm font-medium text-neutral-700">Email</label>
      <input
        id="email"
        type="email"
        v-model="email"
        class="mt-1 w-full rounded-lg border border-neutral-300 px-3 py-2
               focus:outline-none focus:ring-2 focus:ring-neutral-800"
        placeholder="tucorreo@ejemplo.com"
      />
    </div>

    <!-- Botón Enviar -->
    <button
      type="button"
      class="w-full rounded-lg bg-neutral-900 text-white py-2.5
             hover:bg-neutral-800 transition disabled:opacity-50 disabled:cursor-not-allowed"
      :disabled="camposVacios"       
      @click="enviar"             
    >
      Enviar
    </button>

    <!-- Mensajes (condicionales con v-if) -->
    <p v-if="estado === 'error'" class="text-sm text-red-600">
      Completa todos los campos
    </p>
    <p v-if="estado === 'ok'" class="text-sm text-green-600">
      Registro exitoso
    </p>
  </form>
</template>
