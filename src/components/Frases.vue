<script setup lang="ts">  
import { ref } from 'vue';

const frases = ref([
    'Cree en ti y todo será posible.',
    'La disciplina vence al talento.',
    'Hazlo, y si te da miedo, hazlo con miedo.',
    'Pequeños pasos cada día suman grandes logros.',
    'El mejor momento para empezar fue ayer; el segundo mejor es hoy.'
])

const seleccionada = ref<string | null>(null)
const seleccionar = (frase: string) => {
    seleccionada.value = frase
}
</script>

<template>
    <div class="grid gap-3 justify-center md:grid-cols-2 lg:grid-cols-4"
    role="list"
    aria-label="Frases disponibles">
    <button v-for="frase in frases" @click="seleccionar(frase)" :class="seleccionada === frase ? 'bg-neutral-900 text-white border-neutral-900' : 'border-neutral-300 text-neutral-800 '">
        {{ frase }}
    </button>
    </div>
    <div class="mt-6">
    <div
    v-if="seleccionada" class="bg-yellow-100 p-4 rounded text-yellow-900">
    <blockquote class="font-medium">"{{ seleccionada }}"</blockquote>
    </div>
    <p v-else class="text-sm font-neutral-500 texte-center">Seleccione una frase
    </p>
    </div>
</template>