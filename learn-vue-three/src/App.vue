<template>
  <h1>{{ message }}</h1>
  <!-- syntax for v-bind -> v-bind:src="<var_from_script>" OR :src="<var_name>" -->
  <img v-bind:src="imageUrl" alt="" />
  <br />

  <!-- shorthand for v-bind -->
  <img :src="imageUrl" alt="" />
  <br />

  <button @click="changeImage">Change image</button>

  <br />

  <hr />

  <!-- :value is similar to the value in the input box but we use the binds in order to do this -->
  <input type="text" :value="defaultInputText" />

  <hr />

  <p :class="className">Harry Potter</p>

  <!-- define a JS object in :class -->
  <p :class="{ inactive: isInactive, center: isCenter }">Harry Potter</p>

  <!-- define a JS array in :class -->
  <p :class="['active', 'center']">Harry Potter</p>
</template>

<script setup>
import { ref } from "vue";
let message = "Hello, v-bind!";

let imageUrl = ref("/public/images/banner_1.jpg");

// must let vue know to track this varible, so we need to use ref() to make it reactive

function changeImage() {
  imageUrl.value = "/public/images/banner_2.jpg";
}

let defaultInputText = "Write sometthing here...";

// can have multiple classes in :class, and they can be defined as a JS object or a JS array
// can use it to change the css of an element dynamically
// bind the name of a css class to an element, and then use a boolean variable to control whether the class is applied or not

let className = "active";
let isInactive = ref(true);
let isCenter = ref(false);
</script>

<style scoped>
img {
  max-width: 300px;
}

.active {
  color: green;
}

.inactive {
  color: red;
  text-decoration: line-through;
}

.center {
  text-align: center;
}
</style>
