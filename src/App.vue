<script setup lang="ts">
import { ref } from 'vue'
import GaleriaColor from './components/GaleriaColor.vue'

type ColorKey = 'rojo' | 'azul' | 'verde' | 'amarillo'
const colors: ColorKey[] = ['rojo', 'azul', 'verde', 'amarillo']
const selected = ref<ColorKey | null>(null)
</script>

<template>
  <main class="min-h-dvh grid place-items-center bg-neutral-50 p-6">
    <section class="w-full max-w-3xl rounded-2xl bg-white shadow-lg p-6">
      <h1 class="text-xl font-semibold text-center">Galería de Colores</h1>

      <!-- Uso del componente con v-model para la selección -->
      <div class="mt-6">
        <GaleriaColor v-model="selected" :colors="colors" />
      </div>

      <!-- Texto inferior centrado -->
      <p class="mt-6 text-center text-sm">
        <template v-if="selected">
          Seleccionaste: <span class="font-semibold capitalize">{{ selected }}</span>
        </template>
        <template v-else>
          Elegí un color para seleccionarlo.
        </template>
      </p>
    </section>
  </main>
</template>
