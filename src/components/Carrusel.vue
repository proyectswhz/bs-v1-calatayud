<script setup>
defineProps({
  slides: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <div id="carruselCafe" class="carousel slide" data-bs-ride="carousel">
    <div class="carousel-indicators">
      <button
        v-for="(slide, index) in slides"
        :key="slide.id"
        type="button"
        data-bs-target="#carruselCafe"
        :data-bs-slide-to="index"
        :class="{ active: index === 0 }"
        :aria-current="index === 0 ? 'true' : undefined"
        :aria-label="`Slide ${index + 1}`"
      ></button>
    </div>

    <div class="carousel-inner">
      <div
        v-for="(slide, index) in slides"
        :key="slide.id"
        class="carousel-item"
        :class="{ active: index === 0 }"
      >
        <img :src="slide.src" class="d-block w-100" :alt="slide.alt" style="height: 420px; object-fit: cover;">
        <div class="carousel-caption d-none d-md-block">
          <h5>{{ slide.titulo }}</h5>
          <p>{{ slide.texto }}</p>
        </div>
      </div>
    </div>

    <button class="carousel-control-prev" type="button" data-bs-target="#carruselCafe" data-bs-slide="prev">
      <span class="carousel-control-prev-icon" aria-hidden="true"></span>
      <span class="visually-hidden">Anterior</span>
    </button>
    <button class="carousel-control-next" type="button" data-bs-target="#carruselCafe" data-bs-slide="next">
      <span class="carousel-control-next-icon" aria-hidden="true"></span>
      <span class="visually-hidden">Siguiente</span>
    </button>
  </div>
</template>
