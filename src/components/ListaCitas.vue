<!-- Lista de Citas Hijo -->
<template>
  <div class="card p-3 mt-3">
    <h3>Lista de Citas</h3>
    <table class="table table-striped">
      <thead>
        <tr>
          <th>Paciente</th>
          <th>Especialidad</th>
          <th>Prioridad</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(cita, index) in citas" :key="index">
          <td>{{ cita.nombre }}</td>
          <td>{{ cita.especialidad }}</td>
          <td>{{ cita.prioridad }}</td>
          <td>
            <button class="btn btn-danger btn-sm" @click="eliminar(index)">
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
const props = defineProps({
  citas: {
    type: Array,
    required: true,
  },
});

const emit = defineEmits(["eliminar-cita"]);

function eliminar(index) {
  emit("eliminar-cita", index);
}
</script>