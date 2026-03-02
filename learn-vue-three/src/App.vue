<template>
  <div class="card">
    <h2>Message: {{ message }}</h2>
    <h2>Number: {{ number }}</h2>
    <button @click="changeMessageToUpperCase">
      Change message to upper case
    </button>
    <button @click="incrementNumber">Increment number</button>
  </div>
  <div class="card">
    <h2>Name: {{ wizard.name }}</h2>
    <h2>Wand: {{ wizard.wand }}</h2>
    <button @click="changeWizardNameToUpperCase">
      Change name to uppercase
    </button>
    <button @click="changeWizardWandCore">Change wand core</button>
    <button @click="changeWizard">Change wizard</button>
  </div>

  <div class="card">
    <h2>Array: {{ wizards }}</h2>
    <button @click="wizards.push('Draco')">Add Wizard</button>
  </div>
</template>

<script setup>
import { ref } from "vue";

// ref allows vue to track changes to the variable and update the DOM accordingly
let message = ref("Hello, Reactivity!");
// returns the value within a ref object with a .value property
// is a refImplementation of a reactive variable, which means that it can be used in the template and will update the DOM when its value changes
// refs are automatically unwrapped in the template, which means that we do not need to use the .value in the template to access the value
let number = ref(1);

function changeMessageToUpperCase() {
  // we must use the .value property to change the value of a ref variable -> this makes it in the reactivity system and updates the DOM accordingly
  message.value = message.value.toUpperCase();
  console.log(message);
}
function incrementNumber() {
  // we must use the .value property to change the value of a ref variable -> this makes it in the reactivity system and updates the DOM accordingly
  number.value += 1;
  console.log(number.value);
}

// how to make objects and arrays reactive in Vue
let wizard = ref({
  id: 1001,
  name: "Harry Potter",
  house: "Gryffindor",
  age: 17,
  wand: {
    core: "Phoenix feather",
    wood: "Holy",
  },
});

// define our click event handlers for @click events
function changeWizardNameToUpperCase() {
  // we must use the .value property to change the value of a ref variable -> this makes it in the reactivity system and updates the DOM accordingly
  wizard.value.name = wizard.value.name.toUpperCase();
}
function changeWizardWandCore() {
  // we must use the .value property to change the value of a ref variable -> this makes it in the reactivity system and updates the DOM accordingly
  wizard.value.wand.core = "Dragon heartstring";
}
function changeWizard() {
  // we must use the .value property to change the value of a ref variable -> this makes it in the reactivity system and updates the DOM accordingly
  wizard.value = {
    id: 1002,
    name: "Hermione Granger",
    house: "Gryffindor",
    age: 17,
    wand: {
      core: "Veela hair",
      wood: "Holly",
    },
  };
}

// trying this with arrays
let wizards = ref(["Harry", "Hermione", "Ron"]);
</script>

<style scoped>
.card {
  background-color: purple;
  color: white;
  padding: 20px 10px;
  margin-bottom: 10px;
}
</style>
