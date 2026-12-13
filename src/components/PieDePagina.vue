<script setup>
defineProps({
  contacto: {
    type: Object,
    required: true
  }
})
</script>

<template>
  <footer id="contacto" class="py-5 bg-dark text-white">
    <div class="container">
      <div class="row g-4">
        <div class="col-12 col-md-6">
          <h2 class="h4 mb-3">Contacto</h2>
          <p class="mb-2"><strong>Dirección:</strong> {{ contacto.direccion }}</p>
          <p class="mb-2"><strong>Teléfono:</strong> {{ contacto.telefono }}</p>
          <p class="mb-0"><strong>Email:</strong> {{ contacto.email }}</p>
        </div>

        <div class="col-12 col-md-6">
          <h2 class="h4 mb-3">Dónde estamos</h2>
          <iframe
            :src="contacto.mapaUrl"
            width="100%"
            height="220"
            style="border:0;"
            allowfullscreen=""
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
            title="Mapa de la cafetería"
          ></iframe>
        </div>
      </div>

      <hr class="border-secondary my-4">
      <p class="text-center mb-0">© 2026 Café Calatayud · Todos los derechos reservados</p>
    </div>
  </footer>
</template>
