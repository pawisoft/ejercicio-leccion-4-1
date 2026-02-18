<!-- Formulario Hijo -->
<template>
  <div class="card p-3">
    <h3>Agendar Cita</h3>
    <form @submit.prevent="agendarCita">
     
      <div class="mb-3">
        <label class="form-label">Nombre del Paciente</label>
        <input type="text" class="form-control" v-model="nombre" required />
      </div>

      
      <div class="mb-3">
        <label class="form-label">Especialidad</label>
        <select class="form-select" v-model="especialidad" required>
          <option value="Pediatría">Pediatría</option>
          <option value="Cardiología">Cardiología</option>
          <option value="General">General</option>
        </select>
      </div>

      
      <div class="mb-3">
        <label class="form-label">Prioridad</label><br />
        <div class="form-check form-check-inline">
          <input type="radio" id="normal" value="Normal" v-model="prioridad" class="form-check-input" />
          <label for="normal" class="form-check-label">Normal</label>
        </div>
        <div class="form-check form-check-inline">
          <input type="radio" id="urgente" value="Urgente" v-model="prioridad" class="form-check-input" />
          <label for="urgente" class="form-check-label">Urgente</label>
        </div>
      </div>

      
      <button type="submit" class="btn btn-primary">Agendar</button>
    </form>
  </div>
</template>

<script setup>
import { ref } from "vue";

const emit = defineEmits(["nueva-cita"]);

const nombre = ref("");
const especialidad = ref("Pediatría");
const prioridad = ref("Normal");

function agendarCita() {
  const cita = {
    nombre: nombre.value,
    especialidad: especialidad.value,
    prioridad: prioridad.value,
  };

  emit("nueva-cita", cita);

  //limpiar formulario
  nombre.value = "";
  especialidad.value = "Pediatría";
  prioridad.value = "Normal";
}
</script>