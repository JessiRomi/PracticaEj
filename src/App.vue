<script setup lang="ts">
import Tareas from './components/Tareas.vue'

</script>

<template>
 <main class="min-h-dvh bg-neutral-50 grid place-items-center p-6">
  <section class="w-full max-w-lg rounded-2xl bg-white shadow-lg p-6">
    <header class="mb-4 flex items-center justify-between">
      <h1 class="text-2x1 font-semibold">Lista de Tareas</h1>
      <span class="text-xs px-2 py-1 rounded-full bg-neutral-100 text-neutral-700">
        Ejercicio 2
      </span>
    </header>
    <Tareas/>
  </section>
 </main>
</template>
