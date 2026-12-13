<script setup>
defineProps({
  horarios: {
    type: Array,
    required: true
  }
})
</script>

<template>
  <section id="horario" class="py-5 bg-light">
    <div class="container">
      <h2 class="text-center mb-4">Horario</h2>
      <div class="table-responsive">
        <table class="table table-striped table-bordered align-middle">
          <thead class="table-dark">
            <tr>
              <th>Día</th>
              <th>Mañana</th>
              <th>Tarde</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in horarios" :key="item.dia">
              <td>{{ item.dia }}</td>
              <td>{{ item.manana }}</td>
              <td>{{ item.tarde }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>
</template>
