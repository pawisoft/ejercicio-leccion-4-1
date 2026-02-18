<!-- App Padre -->
<template>
  <div class="container mt-4 bg-secondary bg-gradient p-4 border rounded">
    <h1 style="text-align: center; color: #ffffff;">Sistema de Notificaciones de Citas Médicas</h1>
    <FormularioCita @nueva-cita="agregarCita" />
    <ListaCitas :citas="citas" @eliminar-cita="eliminarCita" />
  </div>
</template>

<script setup>
import { ref } from "vue";
import FormularioCita from "./components/FormularioCita.vue";
import ListaCitas from "./components/ListaCitas.vue";

const citas = ref([]);

function agregarCita(cita) {
  citas.value.push(cita);
}

function eliminarCita(index) {
  citas.value.splice(index, 1);
}
</script>