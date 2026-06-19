<script>
import {ref} from 'vue';
const showMessage = ref(true);

function toggle() {
  showMessage.value = !showMessage.value;
}

</script>
<template>
  <button @click="toggle">Toggle</button>
  <h1>Vue is awesome!</h1>
  <h1>Oh no 😢</h1>
</template>
