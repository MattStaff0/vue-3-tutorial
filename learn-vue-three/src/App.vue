<template>
  <div class="card">
    <h1 ref="title">Hello, Template Refs!</h1>
    <input type="text" ref="input" />
    <button @click="printDomElements">Print DOM elements in console log</button>
    <button @click="changeTitle">Change title</button>
  </div>
</template>

<script setup>
import { onMounted, ref } from "vue";

// declare a ref to hold the element reference -> (script)
// the name must match template ref value (template)
const title = ref(null);
const input = ref(null);

function printDomElements() {
  console.log(title.value);
  console.log(input.value);
}

function changeTitle() {
  title.value.innerText = "Title has been changed!";
}

// lifecycle hook to access DOM elements after component is mounted
onMounted(() => {
  input.value.focus();
});
</script>

<style scoped>
.card {
  background-color: purple;
  color: white;
  padding: 20px 10px;
  margin-bottom: 10px;
}
</style>
