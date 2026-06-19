<script setup>
import { ref } from 'vue'

const edad = ref('')
const f_nacimiento = ref('')

const calcularEdad = () => {
    if (!f_nacimiento.value) {
        alert('Por favor, ingresa una fecha de nacimiento válida')
        return
    }

    const fechaNacimiento = new Date(f_nacimiento.value)
    const hoy = new Date()

    let anio = hoy.getFullYear() - fechaNacimiento.getFullYear()
    const mes = hoy.getMonth() - fechaNacimiento.getMonth()

    if (
        mes < 0 ||
        (mes === 0 && hoy.getDate() < fechaNacimiento.getDate())
    ) {
        anio--
    }

    edad.value = anio
}
</script>

<template>
    <div>

        <h1>Calculadora de Edad</h1>
        <input
            type="date"
            v-model="f_nacimiento"
            placeholder="Ingresa tu fecha de nacimiento"
        />

        <button @click="calcularEdad">
            Calcular
        </button>

        <p>Tu edad es: {{ edad }}</p>
    </div>
</template>