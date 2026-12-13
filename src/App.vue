<script setup>
import NavBar from './components/NavBar.vue'
import Carrusel from './components/Carrusel.vue'
import Carta from './components/Carta.vue'
import Horario from './components/Horario.vue'
import PieDePagina from './components/PieDePagina.vue'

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

const productos = [
  {
    id: 1,
    nombre: 'Café con leche',
    descripcion: 'Café espresso con leche cremosa, perfecto para empezar el día.',
    precio: 1.5,
    imagen: 'https://images.unsplash.com/photo-1485808191679-5f86510681a2?w=800&h=600&fit=crop',
    esNuevo: false,
    esVegano: true
  },
  {
    id: 2,
    nombre: 'Tostada de aguacate',
    descripcion: 'Pan artesanal con aguacate, tomate y un toque de aceite de oliva.',
    precio: 3.8,
    imagen: 'https://images.unsplash.com/photo-1541519227354-08fa5d50c44d?w=800&h=600&fit=crop',
    esNuevo: true,
    esVegano: true
  },
  {
    id: 3,
    nombre: 'Croissant de mantequilla',
    descripcion: 'Croissant recién horneado, crujiente por fuera y tierno por dentro.',
    precio: 1.8,
    imagen: 'https://images.unsplash.com/photo-1555507036-ab1f4038808a?w=800&h=600&fit=crop',
    esNuevo: false,
    esVegano: false
  },
  {
    id: 4,
    nombre: 'Zumo natural de naranja',
    descripcion: 'Zumo recién exprimido, sin azúcares añadidos.',
    precio: 2.5,
    imagen: 'https://images.unsplash.com/photo-1613478223719-2ab802602423?w=800&h=600&fit=crop',
    esNuevo: false,
    esVegano: true
  },
  {
    id: 5,
    nombre: 'Tarta de queso',
    descripcion: 'Tarta de queso casera con base de galleta y mermelada.',
    precio: 3.5,
    imagen: 'https://images.unsplash.com/photo-1533134242443-d4fd215305ad?w=800&h=600&fit=crop',
    esNuevo: true,
    esVegano: false
  },
  {
    id: 6,
    nombre: 'Té matcha latte',
    descripcion: 'Té verde matcha con leche suave y espuma.',
    precio: 3.2,
    imagen: 'https://images.unsplash.com/photo-1515823064-d6e0c04616a7?w=800&h=600&fit=crop',
    esNuevo: true,
    esVegano: true
  }
]

const horarios = [
  { dia: 'Lunes', manana: '8:00 - 14:00', tarde: '17:00 - 20:00' },
  { dia: 'Martes', manana: '8:00 - 14:00', tarde: '17:00 - 20:00' },
  { dia: 'Miércoles', manana: '8:00 - 14:00', tarde: '17:00 - 20:00' },
  { dia: 'Jueves', manana: '8:00 - 14:00', tarde: '17:00 - 20:00' },
  { dia: 'Viernes', manana: '8:00 - 14:00', tarde: '17:00 - 21:00' },
  { dia: 'Sábado', manana: '9:00 - 14:30', tarde: '17:00 - 21:00' },
  { dia: 'Domingo', manana: '9:00 - 14:30', tarde: 'Cerrado' }
]

const contacto = {
  direccion: 'Calle Mayor, 12, Calatayud',
  telefono: '976 00 00 00',
  email: 'hola@cafecalatayud.es',
  mapaUrl: 'https://www.google.com/maps?q=Calatayud&output=embed'
}
</script>

<template>
  <NavBar />
  <Carrusel :slides="slides" />
  <Carta :productos="productos" />
  <Horario :horarios="horarios" />
  <PieDePagina :contacto="contacto" />
</template>
