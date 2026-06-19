<script setup>
 import {ref} from 'vue'
   const nuevaTarea = ref('')

const tareas = ref([
  { id: 1, nombre: 'Hacer la compra' },
  { id: 2, nombre: 'Limpiar la casa' },
  { id: 3, nombre: 'Estudiar para el examen' },
  { id: 4, nombre: 'Lavar el coche' }
])

const agregarTarea = () => {
  if (nuevaTarea.value.trim() === '') {
    alert('Por favor, ingrese una tarea válida.')
    return
  }

  tareas.value.push({
    id: tareas.value.length + 1,
    nombre: nuevaTarea.value.trim()
  })

  nuevaTarea.value = ''
}

const eliminarTarea = (id) => {
  tareas.value = tareas.value.filter(
    tarea => tarea.id !== id
  )
}
</script>

<template>
  <div class="contenedor">
    <h1>Lista de Tareas</h1>

    <input
      type="text"
      placeholder="Nueva tarea"
      v-model="nuevaTarea"
    />

    <button @click="agregarTarea">
      Agregar Tarea
    </button>

    <ul>
      <li
        v-for="tarea in tareas"
        :key="tarea.id"
      >
        {{ tarea.nombre }}

        <button @click="eliminarTarea(tarea.id)">
          Eliminar
        </button>
      </li>
    </ul>
  </div>
</template>