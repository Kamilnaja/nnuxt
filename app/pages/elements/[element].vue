<template>
  <div>This is element: {{ currentElement?.name }}</div>
  <img
    :src="currentElement?.img"
    :alt="currentElement?.name"
    class="element-image"
  />
  <button @click="goBack">Go back</button>
</template>

<script setup lang="ts">
import elementsData from "~/assets/elements.json";
import type { Element } from "~/models/element.model";

const route = useRoute();
const elements: Element[] = elementsData;
const currentElement = elements.find(({ id }) => id === route.params.element);

const goBack = () => {
  navigateTo("/elements");
};
</script>

<style scoped>
.element-image {
  width: 300px;
}
</style>
