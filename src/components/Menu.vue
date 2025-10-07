<script setup lang="ts">

const props = withDefaults(defineProps<{
  modelValue: boolean            // v-model
  side?: 'left' | 'right'        // desde qué lado entra
  width?: string                 // ancho (clases Tailwind)
  backdrop?: boolean             // mostrar overlay
  closeOnBackdrop?: boolean      // cerrar al clickear overlay
}>(), {
  side: 'left',
  width: 'w-72 sm:w-80 md:w-96',
  backdrop: true,
  closeOnBackdrop: true,
})

const emit = defineEmits<{ (e:'update:modelValue', v:boolean):void }>()
const close = () => emit('update:modelValue', false)
</script>

<template>
  <!-- Backdrop -->
  <div
    v-show="modelValue && backdrop"
    class="fixed inset-0 z-40 bg-black/40 transition-opacity duration-300"
    :class="modelValue ? 'opacity-100' : 'opacity-0'"
    @click="closeOnBackdrop && close()"
    aria-hidden="true"
  />

  <!-- Panel lateral -->
  <aside
    v-show="modelValue"
    class="fixed inset-y-0 top-0 z-50 bg-white dark:bg-neutral-900 shadow-xl ring-1 ring-black/10 dark:ring-white/10
           transform transition-transform duration-300"
    :class="[
      width,
      side === 'left' ? 'left-0' : 'right-0',
      modelValue ? 'translate-x-0' : (side === 'left' ? '-translate-x-full' : 'translate-x-full')
    ]"
    role="dialog" aria-modal="true"
    @click.stop
  >
    <header class="flex items-center justify-between p-4 border-b border-neutral-200 dark:border-neutral-800">
      <h2 class="text-lg font-semibold">Menú</h2>
      <button class="px-2 py-1 text-sm rounded border" @click="close">✕</button>
    </header>

    <div class="p-4">
      <!-- Contenido del menú (links simulados) -->
      <slot />
    </div>
  </aside>
</template>
