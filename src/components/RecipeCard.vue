<script setup>
import { ref } from 'vue'
import RecipeCardImage from './RecipeCardImage.vue'
import RecipeQuickView from './RecipeQuickView.vue'
defineProps(['recipe'])

const isImage = ref(true)
</script>

<template>
  <section class="recipe-card">
    <RecipeCardImage :recipe v-if="isImage" @click="isImage = false" />
    <RecipeQuickView :recipe v-else @to-image="isImage = true" />
  </section>
</template>

<style scoped>
/* RECIPE CARD STYLES */
.recipe-card {
  width: 100%;
  display: flex;
  flex-direction: column;
  border-radius: 10px;
  box-shadow: 0 0 5px #ddd;
  padding: 15px;
  text-align: center;
}
/* ----------------- */
</style>
