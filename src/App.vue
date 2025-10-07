<script setup lang="ts">
import Frases from './components/Frases.vue';
</script>

<template>
  <main class="min-h-dvh grid place-items-center bg-neutral-50 p-6">
    <section class="w-full max-w-3xl rounded-2xl bg-white shadow-lg p-6">
      <h1 class="text-xl font-semibold text-center"> Seleccion de Frases</h1>
      <div class="mt-6">  <Frases/></div>
    </section>
  </main>
</template>

<style scoped></style>
