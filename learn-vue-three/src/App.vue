<template>
  <h1>{{ message }}</h1>

  <div class="card">
    <h1>Scenario 1: Watch a "ref(primitive value)"</h1>
    <h2>Number: {{ number }}</h2>
    <button @click="number++">Increment number by 1</button>
  </div>

  <div class="card">
    <h1>Scenario 2: Watch a property in "ref(object)"</h1>
    <h2>Name: {{ wizard1.name }}</h2>
    <h2>Wand: {{ wizard1.wand }}</h2>
    <button @click="wizard1.name = wizard1.name.toUpperCase()">
      Change name to upper case
    </button>
    <button @click="changeWizard1Wand">Change wand</button>
    <button @click="wizard1.wand.core = 'Unicorn hair'">
      Change wand core
    </button>
  </div>

  <div class="card">
    <h1>Scenario 3: Watch a "ref(object)"</h1>
    <h2>Name: {{ wizard2.name }}</h2>
    <h2>Wand: {{ wizard2.wand }}</h2>
    <button @click="wizard2.name = wizard2.name.toUpperCase()">
      Change name to upper case
    </button>
    <button @click="wizard2.wand.core = 'Phoenix feather'">
      Change wand core
    </button>
    <button @click="changeWizard">Change wizard</button>
  </div>
</template>

<script setup>
import { ref, watch } from "vue";

let message = ref("Hello, Watch!");
let number = ref(1);

// making our watcher
let unwatch = watch(
  number,
  (newVal, oldVal) => {
    console.log(
      `Watching ref(primitive value) - new value: ${newVal}, old value: ${oldVal}`,
    );
    if (newVal === 5) {
      console.log("stopping watcher...");
      // to stop the watcher, call the unwatch function that is returned by the watch function
      unwatch();
    }
  },
  { immediate: true },
);

// Scenario 2: Watch a property in a ref(object)
let wizard1 = ref({
  id: 1001,
  name: "Harry Potter",
  house: "Gryffindor",
  age: 17,
  wand: {
    core: "Phoenix feather",
    wood: "Holly",
  },
});

function changeWizard1Wand() {
  wizard1.value.wand = {
    core: "Dragon heartstring",
    wood: "Vine",
  };
}

// watching the name and the wand of wizard1
let unwatchWizard1 = watch(
  () => wizard1.value.name,
  () => {
    console.log(`Watching wizard1.name - new name: ${wizard1.value.name}`);
  },
  { immediate: true },
);

let unWatchWizard1wand = watch(
  () => wizard1.value.wand,
  (newVal, oldVal) => {
    console.log(
      `Watching wizard1.wand - new wand: ${JSON.stringify(newVal)}, old wand: ${JSON.stringify(oldVal)}`,
    );
  },
  { immediate: true, deep: true },
);

// Scenario 3: Watch a ref(object)
let wizard2 = ref({
  id: 1003,
  name: "Ron Weasley",
  house: "Gryffindor",
  age: 17,
  wand: {
    core: "Unicorn hair",
    wood: "Willow",
  },
});

function changeWizard() {
  wizard2.value = {
    id: 1002,
    name: "Hermione Granger",
    house: "Gryffindor",
    age: 17,
    wand: {
      core: "Dragon heartstring",
      wood: "Vine",
    },
  };
}

watch(
  wizard2,
  (newVal, oldVal) => {
    console.log(
      `Watching wizard2 - new wizard: ${JSON.stringify(newVal)}, old wizard: ${JSON.stringify(oldVal)}`,
    );
  },
  { deep: true },
);

// array of ref(primirtive value)
watch([number, () => wizard1.value.name, wizard2], (newVal, oldVal) => {
  console.log(
    `Watching an array of ref(primitive value) - new values: ${JSON.stringify(
      newVal,
    )}, old values: ${JSON.stringify(oldVal)}`,
  );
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
