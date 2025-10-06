<script setup lang="ts">
import { defineProps, defineEmits } from 'vue'

type ColorKey = 'rojo' | 'azul' | 'verde' | 'amarillo'

const props = defineProps<{
 colors: ColorKey[]
  modelValue: ColorKey | null
}>()

const emit = defineEmits<{
  (e: 'update:modelValue', v: ColorKey | null): void
}>()

// Declaramos explícitamente las clases para que Tailwind no las purgue
const colorClasses: Record<ColorKey, string> = {
  rojo: 'bg-red-500',
  azul: 'bg-blue-500',
  verde: 'bg-green-500',
  amarillo: 'bg-yellow-400',
}

function select(c: ColorKey) {
  emit('update:modelValue', c)
}
</script>

<template>
  <!-- Grid centrado y responsive -->
  <div
    class="grid gap-4 justify-center place-items-center
           grid-cols-2 sm:grid-cols-3 md:grid-cols-4"
    role="list"
    aria-label="Colores disponibles"
  >
    <button
      v-for="c in colors"
      :key="c"
      type="button"
      class="h-24 w-24 rounded-xl shadow-sm transition hover:scale-[1.02]
             focus-visible:outline-none ring-offset-2 ring-offset-white"
      :class="[
        colorClasses[c],
        modelValue === c && 'ring-4 ring-black'
      ]"
      @click="select(c)"
      :aria-pressed="modelValue === c"
      :title="`Seleccionar ${c}`"
    >
      <span class="sr-only">Color {{ c }}</span>
    </button>
  </div>
</template>