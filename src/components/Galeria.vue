<script setup lang="ts">
import { ref } from 'vue';
import ImagenDetalle from './ImagenDetalle.vue';
type Foto = {src: string, titulo: string}

const imagenes = ref<Foto[]>([
    {src: '/img/1.jpg', titulo: 'Galeria 1'},
    {src: '/img/2.jpg', titulo: 'Galeria 2'},
    {src: '/img/3.jpg', titulo: 'Galeria 3'},
    {src: '/img/4.jpg', titulo: 'Galeria 4'},
    {src: '/img/5.jpg', titulo: 'Galeria 5'},
    {src: '/img/6.jpg', titulo: 'Galeria 6'},
])

const seleccionada = ref<Foto | null>(null)
function verDetalle(foto: Foto){
    seleccionada.value = foto
}

function cerrarDetalle(){
    seleccionada.value = null
}
</script>

<template>
  <!-- Miniaturas (v-for + v-on:click) -->
  <div
    class="grid gap-4 justify-center
           grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6"
    role="list"
    aria-label="Miniaturas"
  >
    <button
      v-for="f in imagenes"
      :key="f.src"
      type="button"
      class="group relative overflow-hidden rounded-xl border border-neutral-200 hover:shadow-md transition"
      @click="verDetalle(f)"
      :title="`Ver: ${f.titulo}`"
    >
      <!-- v-bind:src y v-bind:alt (shorthand :) -->
      <img
        :src="f.src"
        :alt="f.titulo"
        class="h-24 w-24 object-cover md:h-28 md:w-28"
      />
      <span class="absolute bottom-0 left-0 right-0 bg-black/40 text-white text-xs px-2 py-1">
        {{ f.titulo }}
      </span>
    </button>
  </div>

  <!-- Detalle (v-show: solo visible si hay seleccionada) -->
  <div class="mt-6">
    <ImagenDetalle
      v-show="!!seleccionada"
      :src="seleccionada ? seleccionada.src : ''"
      :alt="seleccionada ? seleccionada.titulo : ''"
      :titulo="seleccionada ? seleccionada.titulo : ''"
      @close="cerrarDetalle"
    />

    <!-- Mensaje si no hay selección -->
    <p v-show="!seleccionada" class="text-center text-sm text-neutral-500">
      Selecciona una imagen para ver el detalle
    </p>
  </div>
</template>