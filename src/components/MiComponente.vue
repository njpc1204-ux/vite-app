<script setup>
   import {ref} from 'vue';

   const message = ref('Hola mundo');
   const counter = ref(0);
   function increment() {
     counter.value++
   }

   function oninput(e) {
     message.value = e.target.value
   }
 
</script>

<template>
    <div id="center">
    <input type="text" v-model="message" placeholder="Escribe algo..." />
      <h1>{{ message }}</h1>
      <button @click="increment">Contar</button>
       <p>El contador es:
        {{ counter }}
    </p>
   </div>
</template>