# BS-V1 — Web de una cafetería

Proyecto de la Tarea 1 (nivel fácil) de Desarrollo de Interfaces.  
Web de la cafetería "Café Calatayud" hecha con Vue 3 y Bootstrap.

## Tecnologías

- Vue 3 (Vite)
- Bootstrap 5

## Instalación y ejecución

```bash
npm install
npm run dev
```

## Estructura de componentes

- `App.vue`: define los datos (slides, productos, horarios y contacto) y monta la página.
- `NavBar.vue`: barra de navegación fija con enlaces a las secciones.
- `Carrusel.vue`: carrusel con imágenes del local/productos.
- `Carta.vue`: sección de carta que recorre los productos con `v-for`.
- `Producto.vue`: tarjeta de producto (nombre, descripción, precio, imagen y badges).
- `Horario.vue`: tabla de horarios con estilo `table-striped`.
- `PieDePagina.vue`: sección de contacto con dirección y mapa.
