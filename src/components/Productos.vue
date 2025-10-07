<script setup lang="ts">
import { ref, computed } from 'vue'

type Producto = { id: number; nombre: string; precio: number }

const productos = ref<Producto[]>([
  { id: 1, nombre: 'Yerba Baldo 1kg',       precio: 9700 },
  { id: 2, nombre: 'Canarias 1kg',          precio: 9800 },
  { id: 3, nombre: 'Reiverde Premium',      precio: 8500 },
  { id: 4, nombre: 'Pindaré 1kg',           precio: 7400 },
  { id: 5, nombre: 'Verdecita 1kg',         precio: 7400 },
  { id: 6, nombre: 'Canarias Ed. Especial', precio: 10500 },
])

/** Carrito como array de productos agregados */
const carrito = ref<Producto[]>([])

/** Agregar una unidad */
function agregar(p: Producto) {
  carrito.value.push(p)
}

/** Quitar UNA unidad del producto (si hay) */
function quitarUna(p: Producto) {
  const i = carrito.value.findIndex(x => x.id === p.id)
  if (i !== -1) carrito.value.splice(i, 1)
}

/** Eliminar TODAS las unidades del producto del carrito */
function eliminarProducto(p: Producto) {
  carrito.value = carrito.value.filter(x => x.id !== p.id)
}

/** Vaciar carrito (opcional) */
function vaciarCarrito() {
  carrito.value = []
}

/** Mapa id -> cantidad en el carrito (derivado) */
const cantidades = computed(() => {
  const map = new Map<number, number>()
  for (const p of carrito.value) {
    map.set(p.id, (map.get(p.id) ?? 0) + 1)
  }
  return map
})

/** Helpers: cantidad por producto y total del carrito */
const qty = (p: Producto) => cantidades.value.get(p.id) ?? 0
const total = computed(() => carrito.value.reduce((acc, p) => acc + p.precio, 0))

/** Productos únicos con cantidad > 0 para render del carrito */
const agregados = computed(() => productos.value.filter(p => qty(p) > 0))
</script>

<template>
  <!-- Grid de tarjetas de productos -->
  <div class="grid gap-4 justify-center grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-3">
    <article
      v-for="p in productos"
      :key="p.id"
      class="rounded-xl border p-4 transition hover:shadow-md"
      :class="qty(p) > 0
        ? 'ring-2 ring-green-500 border-green-300 bg-green-50/40'
        : 'border-neutral-200 bg-white'"
    >
      <header class="mb-2">
        <h2 class="font-medium text-neutral-900">{{ p.nombre }}</h2>
        <p class="text-sm text-neutral-500">
          ${{ p.precio.toLocaleString('es-AR') }}
        </p>
      </header>

      <div class="mt-3 flex gap-2">
        <button
          type="button"
          class="flex-1 rounded-lg bg-neutral-900 text-white py-2 hover:bg-neutral-800 active:scale-[0.98] transition"
          @click="agregar(p)"
          :title="`Agregar ${p.nombre}`"
        >
          {{ qty(p) > 0 ? 'Agregar otra' : 'Agregar al carrito' }}
        </button>

        <!-- Quitar una desde la tarjeta (opcional) -->
        <button
          v-if="qty(p) > 0"
          type="button"
          class="px-3 rounded-lg border border-neutral-300 hover:bg-neutral-50 transition"
          @click="quitarUna(p)"
          :title="`Quitar una de ${p.nombre}`"
        >
          −
        </button>
      </div>

      <p v-if="qty(p) > 0" class="mt-2 text-xs text-neutral-600">
        En carrito: <strong>x{{ qty(p) }}</strong>
      </p>
    </article>
  </div>

  <!-- Carrito -->
  <section class="mt-8">
    <div class="mb-3 flex items-center justify-between">
      <h3 class="text-lg font-semibold">Carrito</h3>
      <button
        v-if="carrito.length > 0"
        class="text-sm rounded border border-neutral-300 px-3 py-1 hover:bg-neutral-50 transition"
        @click="vaciarCarrito"
      >
        Vaciar carrito
      </button>
    </div>

    <!-- Estado vacío -->
    <p v-if="carrito.length === 0" class="text-neutral-500 text-sm">
      Tu carrito está vacío
    </p>

    <!-- Lista del carrito (agrupada) -->
    <ul v-else class="space-y-2">
      <li
        v-for="p in agregados"
        :key="p.id"
        class="rounded-lg border px-3 py-2 flex items-center justify-between gap-3"
        :class="qty(p) >= 2 ? 'bg-yellow-50 border-yellow-300' : 'bg-white border-neutral-200'"
      >
        <div class="min-w-0">
          <p class="font-medium text-neutral-800 truncate">
            {{ p.nombre }}
            <span class="ml-2 text-xs text-neutral-500">x{{ qty(p) }}</span>
          </p>
          <p class="text-xs text-neutral-500">
            ${{ p.precio.toLocaleString('es-AR') }} c/u
          </p>
        </div>

        <div class="flex items-center gap-2">
          <!-- Controles cantidad -->
          <button
            class="rounded-md border border-neutral-300 w-8 h-8 grid place-items-center hover:bg-neutral-50 transition"
            @click="quitarUna(p)"
            :title="`Quitar una de ${p.nombre}`"
          >−</button>

          <button
            class="rounded-md border border-neutral-300 w-8 h-8 grid place-items-center hover:bg-neutral-50 transition"
            @click="agregar(p)"
            :title="`Agregar una de ${p.nombre}`"
          >+</button>

          <!-- Eliminar TODAS las unidades -->
          <button
            class="rounded-md border border-red-300 text-red-600 px-2 py-1 hover:bg-red-50 transition"
            @click="eliminarProducto(p)"
            :title="`Eliminar ${p.nombre} del carrito`"
          >
            🗑
          </button>

          <!-- Subtotal -->
          <div class="text-sm font-semibold w-24 text-right">
            ${{ (p.precio * qty(p)).toLocaleString('es-AR') }}
          </div>
        </div>
      </li>

      <!-- Total -->
      <li class="pt-2 mt-2 border-t border-neutral-200 flex justify-between">
        <span class="text-sm text-neutral-600">Total</span>
        <span class="font-semibold">${{ total.toLocaleString('es-AR') }}</span>
      </li>
    </ul>
  </section>
</template>
