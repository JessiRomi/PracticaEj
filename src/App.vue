<script setup lang="ts">
import { ref } from 'vue'
import Menu from './components/Menu.vue'

const open = ref(false)
</script>

<template>
  <main class="min-h-dvh grid place-items-center p-6 bg-neutral-50 dark:bg-neutral-950 text-neutral-900 dark:text-neutral-100">
    <button
      class="px-4 py-2 rounded-lg bg-neutral-900 text-white hover:bg-neutral-800 transition"
      @click="open = true"
    >
      Abrir menú
    </button>

    <!-- Menú reutilizable con v-model -->
    <Menu v-model="open" side="left">
      <ul class="space-y-2">
        <li><a href="#" class="block rounded px-3 py-2 hover:bg-neutral-100 dark:hover:bg-neutral-800">Inicio</a></li>
        <li><a href="#" class="block rounded px-3 py-2 hover:bg-neutral-100 dark:hover:bg-neutral-800">Productos</a></li>
        <li><a href="#" class="block rounded px-3 py-2 hover:bg-neutral-100 dark:hover:bg-neutral-800">Contacto</a></li>
      </ul>
    </Menu>
  </main>
</template>
