<template>
  <main>
    <h1>Counter: {{ counter }}</h1>
    <img src="../images/xuxa_the_kitten.jpg" @click="counter++" />
  </main>
</template>
<script setup>
import { ref } from "vue";

const counter = ref(0);
</script>
<style>
body {
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>
