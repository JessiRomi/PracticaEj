<script setup lang="ts">
import { computed } from 'vue'

/** Prop requerida: número a mostrar */
const props = defineProps<{ valor: number }>()

/** Derivado reactivo: ¿es par? */
const esPar = computed(() => props.valor % 2 === 0)
</script>


<template>
  <div class="text-4xl font-bold tracking-tight">
    <span
      class="tabular-nums"
      :class="esPar ? 'text-green-600' : 'text-red-600'"
    >
      {{ valor }}
    </span>
  </div>
  <p class="mt-1 text-sm text-neutral-500">
    {{ esPar ? 'Número par' : 'Número impar' }}
  </p>
</template>

