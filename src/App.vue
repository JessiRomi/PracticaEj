<script setup lang="ts">
import Productos from './components/Productos.vue'
</script>

<template>
  <main class="min-h-dvh grid place-items-center bg-neutral-50 p-6">
    <section class="w-full max-w-5xl rounded-2xl bg-white shadow-lg p-6">
      <h1 class="text-xl font-semibold text-center">Tienda — Mini Carrito</h1>
      <Productos class="mt-6" />
    </section>
  </main>
</template>
