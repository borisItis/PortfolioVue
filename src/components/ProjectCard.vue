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

<style lang="scss" scoped>
$bg-color: #f5f5f5;
$text-color: #000;
$shadow: rgba(0, 0, 0, 0.05);
$font: 'Roboto', sans-serif;

.project-card {
  background: $bg-color;
  border-radius: 0.75rem;
  width: 75%;
  box-shadow: 0 2px 8px $shadow;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;

  &:hover {
    cursor: pointer;
    transform: translateY(-4px);
    box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
  }

  &__image {
    width: 100%;
    height: 23.438rem;
    margin-bottom: 1rem;
    border-top-left-radius: 0.75rem;
    border-top-right-radius: 0.75rem;
    object-fit: cover;
  }

  &__title {
    text-align: center;
    color: $text-color;
    font-weight: 600;
    font-family: $font;
    font-size: 1.5rem;
    margin-bottom: 0.5rem;
  }

  @media (max-width: 1024px) {
    width: 85%;

    &__image {
      height: 20rem;
    }

    &__title {
      font-size: 1.4rem;
    }
  }

  @media (max-width: 768px) {
    width: 90%;

    &__image {
      height: 18rem;
    }

    &__title {
      font-size: 1.25rem;
    }
  }

  @media (max-width: 480px) {
    width: 100%;

    &__image {
      height: 15rem;
    }

    &__title {
      font-size: 1.1rem;
    }
  }
}
</style>
