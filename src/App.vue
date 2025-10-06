<script setup lang="ts">
import { ref } from 'vue'
import Contador from './components/Contador.vue'

const contador = ref<number>(0)
const increment = () => { contador.value += 1}
const decrement = () => { contador.value -= 1}

</script>

<template>
  <main  class="min-h-dvh grid place-items-center bg-neutral-50 p-6">
    <section class="w-full max-w-md rounded-2x1 bg-white shadow-lg p-6">
      <header class="flex items-center justify-between">
        <h1 class="text-xl font-semibold"> Contador </h1>
        <span class="text-xs px-2 py-1 rounded-full" :class="contador % 2 === 0 ? 'bg-green-100 text-green-800' : 'bg-red-100 text-red-800'">
          {{ contador % 2 === 0 ? 'Par' : 'Impar' }}
        </span>
      </header>
      <div class="mt-6 flex flex-col items-center gap-2">
        <Contador :valor="contador" />
      </div>
      <div class="mt-6 grid  grid-cols-2 gap-3">
        <button class="h-11 rounded-x1 border border-r-neutral-200 hover:bg-neutral-50 active:scale[0.98] transition" @click="decrement" aria-label="Decrementar">Decrementar</button>
        <button class="h-11 rounded-x1 bg-neutral-900 text-white hover:bg-neutral-800 active:scale[0.98] transition" @click="increment" aria-label="Incrementar">Incrementar</button>
      </div>
    </section>
  </main>
</template>
