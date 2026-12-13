<script setup>
defineProps({
  producto: {
    type: Object,
    required: true
  }
})

const precioFormateado = (precio) => {
  return new Intl.NumberFormat('es-ES', { style: 'currency', currency: 'EUR' }).format(precio)
}
</script>

<template>
  <div class="col-12 col-md-6 col-lg-4 mb-4">
    <div class="card h-100">
      <img :src="producto.imagen" class="card-img-top" :alt="producto.nombre" style="height: 220px; object-fit: cover;">
      <div class="card-body d-flex flex-column">
        <div class="mb-2">
          <span v-if="producto.esNuevo" class="badge text-bg-success me-2">Nuevo</span>
          <span v-if="producto.esVegano" class="badge text-bg-success">Vegano</span>
        </div>
        <h5 class="card-title">{{ producto.nombre }}</h5>
        <p class="card-text">{{ producto.descripcion }}</p>
        <p class="fw-bold mt-auto mb-0">{{ precioFormateado(producto.precio) }}</p>
      </div>
    </div>
  </div>
</template>
