<script setup lang="ts">
const props = defineProps<{
  src: string
  alt?: string
  titulo?: string
}>()

const emit = defineEmits<{ (e: 'close'): void }>()
</script>

<template>
  <div class="rounded-2xl border border-yellow-200 bg-yellow-100 p-4">
    <header class="mb-3 flex items-center justify-between">
      <h2 class="font-semibold text-yellow-900">
        {{ titulo || 'Detalle' }}
      </h2>
      <button
        type="button"
        class="rounded-md border border-yellow-300 bg-white/60 px-3 py-1 text-sm hover:bg-white transition"
        @click="$emit('close')"
      >
        Cerrar
      </button>
    </header>

    <img
      :src="src"
      :alt="alt || 'Imagen seleccionada'"
      class="w-full max-h-[60vh] object-contain rounded-lg"
    />
  </div>
</template>
