<template>
  <h1>{{ message }}</h1>

  <button v-on:click="replaceText('v-on is fun!')">Replace Text</button>
  <button v-on:click="replaceText('v-on is fun!')">Replace Text</button>

  <hr />

  <p>An input field where users can only enter numbers</p>
  <!-- $event is the event object passed to the handler -->
  <input type="text" @keydown="handleInput($event)" />

  <hr />

  <!-- event modifier -->
  <div
    style="width: 100px; height: 100px; background-color: aqua"
    @contextmenu.prevent="console.log('Show a custom context menu')"
  ></div>

  <hr />

  <div id="mouseover" @mouseover="fun1">
    <textarea @mouseover.stop="fun2($event)">This is a text area</textarea>
  </div>

  <hr />

  <div>
    Press down the "Enter" key will trigger a console log print:
    <input
      type="text"
      @keydown.enter="console.log('You pressed the Enter key.')"
    />
  </div>
  <div>
    Press down the "Arrow Down" key will trigger a console log print:
    <input
      type="text"
      @keydown.down="console.log('You pressed the Arrow Down key.')"
    />
  </div>
  <div>
    Press down the "Space" key will trigger a console log print:
    <input
      type="text"
      @keydown.space="console.log('You pressed the Space key.')"
    />
  </div>
  <div>
    Press down the "b" key will trigger a console log print:
    <input type="text" @keydown.b="console.log('You pressed the B key.')" />
  </div>
  <div>
    Press down the "Ctrl c" will trigger a console log print:
    <input type="text" @keydown.ctrl.c="console.log('You pressed Ctrl c.')" />
  </div>
</template>

<script setup>
import { ref } from "vue";
const message = ref("Hello V-on!");

function replaceText(newText) {
  message.value = newText;
}

// passing the event object to the handler function
function handleInput(event) {
  // Allow only numbers (key codes 48-57 for 0-9)
  if (event.keyCode < 48 || event.keyCode > 57) {
    event.preventDefault(); // Prevent the default action if it's not a number
  }
}

function fun1() {
  console.log("Mouse over the div");
}

function fun2(event) {
  console.log("Mouse over the textarea");
  // event.stopPropagation(); // Prevent the event from bubbling up to the div
}
</script>

<style scoped>
#mouseover {
  margin: 100px;
  text-align: right;
  background-color: purple;
  width: 300px;
  height: 300px;
}
</style>
