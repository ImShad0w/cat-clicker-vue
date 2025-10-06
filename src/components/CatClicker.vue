<template>
  <main>
    <div v-for="cat in cats" :id="id" class="cat">
      <h1>Count: {{ cat.counter }} Name: {{ cat.name }}</h1>
      <img :src="cat.image" @click="cat.counter++" />
    </div>
  </main>
</template>
<script setup>
import xuxa from "../images/xuxa_the_kitten.jpg";
import fluffy from "../images/fluffy_cat.jpg";
import { ref } from "vue";
let id = 0;
const cats = ref([
  { id: id++, image: xuxa, counter: 0, name: "Xuxa" },
  { id: id++, image: fluffy, counter: 0, name: "Fluffy" },
]);
</script>
<style>
body {
  display: flex;
  flex-direction: column;
  align-items: center;
}
</style>
