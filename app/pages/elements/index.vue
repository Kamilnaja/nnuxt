<template>
  <button @click="show = !show" class="toggle-button">Toggle visibility</button>
  <Transition name="fade">
    <ul class="elements-wrapper" v-if="show">
      <li
        v-for="element in elements"
        :key="element.name"
        class="element-wrapper"
      >
        <NuxtLink
          :to="{
            name: 'elements-element',
            params: {
              element: element.id,
            },
          }"
        >
          <img :src="element.img" :alt="element.name" class="element-image" />
          <p class="element-name">{{ element.name }}</p>
        </NuxtLink>
      </li>
    </ul>
  </Transition>
</template>

<script setup lang="ts">
import elementsData from "~/assets/elements.json";
import type { Element } from "~/models/element.model";

const show = ref(true);
const elements: Element[] = elementsData;
</script>

<style scoped>
.elements-wrapper {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  list-style: none;
  padding: 0;
}
.element-wrapper {
  min-width: 150px;
  border: 1px solid #ccc;
  display: flex;
  flex-direction: column;
  place-items: center;
}
.element-image {
  width: 100px;
}
.element-name {
  text-align: center;
}

/* Start and end states */
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* The "moving" part */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.toggle-button {
  margin-bottom: 16px;
  padding: 8px 16px;
  background-color: #49240f;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>
