<script setup>
import NavBar from './components/NavBar.vue'
import Carrusel from './components/Carrusel.vue'

const slides = [
  {
    id: 1,
    src: 'https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=1200&h=600&fit=crop',
    alt: 'Café servido en taza',
    titulo: 'El mejor café del barrio',
    texto: 'Empieza el día con energía y buen sabor.'
  },
  {
    id: 2,
    src: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=1200&h=600&fit=crop',
    alt: 'Desayuno con café y bollería',
    titulo: 'Desayunos y meriendas',
    texto: 'Dulces y salados para cualquier momento.'
  },
  {
    id: 3,
    src: 'https://images.unsplash.com/photo-1445116572660-236099ec97a0?w=1200&h=600&fit=crop',
    alt: 'Interior de cafetería',
    titulo: 'Un sitio para quedarte',
    texto: 'Un espacio cómodo para estudiar, trabajar o charlar.'
  }
]
</script>

<template>
  <NavBar />
  <Carrusel :slides="slides" />
</template>
