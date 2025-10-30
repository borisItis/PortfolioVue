<template>
  <div class="project-card" @click="$emit('click')">
    <img :src="image" :alt="title" class="project-card__image" />
    <h3 class="project-card__title">{{ title }}</h3>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  image: String,
})
</script>

<style scoped>
.project-card {
  background: #f5f5f5;
  border-radius: 0.75rem;
  width: 75%;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  transition: 0.2s;
}

.project-card:hover {
  cursor: pointer;
}

.project-card:hover {
  transform: translateY(-4px);
}

.project-card__image {
  width: 100%;
  height: 23.438rem;
  margin-bottom: 1rem;
}

.project-card__title {
  text-align: center;
  color: #000;
  font-weight: 600;
  font-family: 'Roboto', sans-serif;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}
</style>
