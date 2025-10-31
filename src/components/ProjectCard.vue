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
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.project-card:hover {
  cursor: pointer;
  transform: translateY(-4px);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
}

.project-card__image {
  width: 100%;
  height: 23.438rem;
  margin-bottom: 1rem;
  border-top-left-radius: 0.75rem;
  border-top-right-radius: 0.75rem;
}

.project-card__title {
  text-align: center;
  color: #000;
  font-weight: 600;
  font-family: 'Roboto', sans-serif;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

@media (max-width: 1024px) {
  .project-card {
    width: 85%;
  }

  .project-card__image {
    height: 20rem;
  }

  .project-card__title {
    font-size: 1.4rem;
  }
}

@media (max-width: 768px) {
  .project-card {
    width: 100%;
  }

  .project-card__image {
    height: 18rem;
  }

  .project-card__title {
    font-size: 1.25rem;
  }
}

@media (max-width: 480px) {
  .project-card {
    width: 100%;
  }

  .project-card__image {
    height: 15rem;
  }

  .project-card__title {
    font-size: 1.1rem;
  }
}
</style>
