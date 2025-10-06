<script setup lang="ts">
defineProps<{
    tarea: {
        id: number
        titulo: string
        done: boolean
    }
}>()

defineEmits<{
    (e:'toggle', id: number): void
    (e: 'remove', id: number): void
}>()

</script>

<template>
    <li class="group flex items-center gap-3 rounded-xl border border-neutral-200 px-3 py-2 hover:bg-neutral-50">
        
    <button 
        class="shrink-0 h-5 w-5 rounded border border-neutral-300 grid place-items-center"
        :aria-pressed="tarea.done"
        @click="$emit ('toggle', tarea.id)"
        :title="tarea.done ? 'Marcar como pendiente':'Marcar como hecha'">
    
        <span v-if="tarea.done" class="text-xs"> x </span>
    
    </button>
    <p class="flex-1 text-sm":class="tarea.done ? 'line-through text-neutral-400':'text-neutral-800'">
        {{ tarea.titulo }}
    </p>
    <button class="opacity-70 hover:opacity-100 text-neutral-500 hover:text-red-600 transition"
    @click="$emit('remove', tarea.id)"
    title= "Eliminar tarea" > X
     </button>
    </li>
</template>