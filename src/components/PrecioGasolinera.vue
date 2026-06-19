<script setup>
import { ref } from 'vue'

const dinero = ref(0)
const precioGalon = 3.31
const galones = ref(0)

const calcular = () => {
  galones.value = dinero.value / precioGalon
}
</script>

<template>
  <div class="contenedor">
    <h2> Calculadora de Gasolina</h2>

    <label>Ingrese el dinero:</label>

    <input
      type="number"
      v-model.number="dinero"
      placeholder="Ingrese la cantidad de dinero"
    />

    <button @click="calcular">
      Calcular
    </button>

    <p v-if="galones > 0" class="resultado">
      <strong>{{ galones.toFixed(2) }} galones</strong>
    </p>
  </div>
</template>

 <style scoped>
.contenedor {
  max-width: 400px;
  margin: 50px auto;
  padding: 25px;
  background: #ffffff;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
  text-align: center;
  font-family: Arial, sans-serif;
}

h2 {
  color: #2c3e50;
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
  color: #555;
}

input {
  width: 100%;
  padding: 10px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  margin-bottom: 15px;
  box-sizing: border-box;
  transition: 0.3s;
}

input:focus {
  border-color: #42b983;
  outline: none;
}

button {
  background: #42b983;
  color: white;
  border: none;
  padding: 12px 25px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  background: #369f6e;
  transform: scale(1.05);
}

.resultado {
  margin-top: 20px;
  font-size: 20px;
  color: #2c3e50;
  background: #e8f8f0;
  padding: 12px;
  border-radius: 8px;
}
</style> 