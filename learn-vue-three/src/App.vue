<template>
  <h1>{{ message }}</h1>
  <p>
    What has keys but can't open locks, space but no room, and you can enter but
    can't go outside? What am I?
  </p>

  <button style="width: 200px" @click="showAnswer = !showAnswer">
    {{ showAnswer ? "Hide Answer" : "Show Answer" }}
  </button>

  <!-- v-show directive vs v-if -->

  <!-- v-if will not be rendered in the DOM until the condition is met -->
  <div v-if="showAnswer">A keyboard</div>

  <!-- v-show is rendered in the dom tree but uses display: none ; better if will be toggled frequently -->
  <div v-show="showAnswer">A keyboard</div>

  <!-- <div v-if="Math.random() > 0.5">Now you see me</div>
  <div v-else>Now you don't</div> -->
</template>

<script setup>
import { ref } from "vue";

let message = ref("Hello Vue 3!");
let showAnswer = ref(false);
</script>

<style lang="scss" scoped></style>
