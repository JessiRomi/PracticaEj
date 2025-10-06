<script setup lang="ts">
import {ref} from 'vue'
import TareaItem from './TareaItem.vue';

type Tarea = {
    id:number
    titulo: string
    done: boolean
}

const nuevaTarea =ref('')
const tareas =ref<Tarea[]>([])

const agregar = () =>{
    const titulo =nuevaTarea.value
    if(!titulo) return
    tareas.value.push({
        id:Date.now(),
        titulo,
        done: false,
    })
    nuevaTarea.value=''
}

const toggleHecha = (id: number) => {
    const t = tareas.value.find(x => x.id === id)
    if(t) t.done =!t.done
}

const eliminar = (id: number) =>{
    tareas.value = tareas.value.filter(x => x.id!== id)
}
</script>
 <template>
    <form class="flex gap-2"@submit.prevent="agregar">
        <input v-model.trim="nuevaTarea"
        type="text" 
        class="flex-1 border-neutral-300 rounded-lg px-3 py-2 focus:outline-none focus:ring-neutral-800"
        placeholder="Escribir una tarea"
        aria-label="Nueva tarea"/>
        <button
        type="submit" 
        class="px-4 py-2 rounded-lg bg-neutral-900 text-white hover:bg-neutral-800 active:scale-[0.98] transition">
        Agregar 
        </button>
    </form>

    <div v-if="tareas.length ===0" class="mt-6 text-neutral-500 text-sm"> 
        no hay tarea aún
    </div>
    
    <ul v-else class="mt-4 space-y-2">
        <TareaItem
        v-for="t in tareas"
        :key="t.id"
        :tarea="t"
        @toggle="toggleHecha"
        @remove="eliminar" />
    </ul>
 </template>