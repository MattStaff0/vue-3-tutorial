<template>
  <h1>{{ message }}</h1>
  <div class="card">
    <h2 ref="title">This is the App component.</h2>
    <h2>Number: {{ number }}</h2>
    <button @click="number++">Increment number by one</button>
    <button @click="isShow = !isShow">Toggle component1</button>
    <Component1 v-if="isShow"></Component1>
  </div>
</template>

<script setup>
// any file with a .vue is a Vue component, which can contain three optional sections: <template>, <script>, and <style>.

import {
  ref,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
} from "vue";

// importing the Component1 component, which is a child component of App.vue
import Component1 from "./Component1.vue";

let message = ref("Hello, Lifecycle hooks!");
let number = ref(1);
let title = ref();

// done in the setup method, all of this is in the setup method
console.log("App component is setup...");

// 2. on before mount hook
onBeforeMount(() => {
  console.log("App component is about to be mounted...");
  console.log(number.value);

  // no dom nodes have been mounted yet
  console.log(title.value);
});

// when is a DOM node mounted?
//     1. all of its synchronous child components have been mounted
//     2. its own DOM tree has veen ncreated and inserted into the parent container

// 3. on mounted hook function
//     making a callback that will be called when the component is mounted
//     This is a good time to make API calls, or do any setup that requires the DOM to be ready
onMounted(() => {
  console.log("App component has been mounted...");
  // see that we now have access to the html template ref
  console.log(title.value);
});

// 4. on before update hook
onBeforeUpdate(() => {
  console.log("App component is before update.");
});

// 5. on updated hook
onUpdated(() => {
  console.log("App component is updated.");
});

// 6. on before unmount hook
onBeforeUnmount(() => {
  console.log("App component is before unmount.");
});

// 7. on unmounted hook
onUnmounted(() => {
  console.log("App component is unmounted.");
});

// When is a component considered unmounted?
//     1. All of its child components have been unmounted
//     2. all of it associated reactive effects have been stopped (refs // watchers // hooks)

// watcher that tracks the number ref
watch(number, () => {
  console.log("number changes!");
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
