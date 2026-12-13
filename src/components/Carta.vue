<script setup>
import Producto from './Producto.vue'

defineProps({
  productos: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <section id="carta" class="py-5">
    <div class="container">
      <h2 class="text-center mb-4">Nuestra carta</h2>
      <div class="row">
        <Producto
          v-for="producto in productos"
          :key="producto.id"
          :producto="producto"
        />
      </div>
    </div>
  </section>
</template>
