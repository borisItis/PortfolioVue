<template>
  <section id="about" class="about">
    <div class="about__image">
      <img src="../assets/aboutImage.jpg" class="about__image-img" alt="" />
    </div>
    <div class="about__content">
      <h2 class="about__content-tittle">About me</h2>
      <p class="about__content-description">
        Hi, I'm Boris! Frontend developer from Grodno, Belarus. I can develop responsive websites
        from scratch and turn them into modern user-friendly web applications. Transforming my
        creativity and knowledge into websites has been my passion for over a year. I help different
        clients make a name for themselves online. I am always eager to learn about the latest
        technologies and frameworks.
      </p>
      <button class="about__content-button" @click="openCV">View My CV</button>
    </div>
  </section>
</template>

<script setup>
import CV from '../assets/CV.pdf'
const openCV = () => {
  window.open(CV, '_blank')
}
</script>

<style lang="scss" scoped>
$accent: #fbff00;
$text-light: #ddd;
$text-gray: #999;
$font: 'Roboto', sans-serif;

.about {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3rem;
  padding: 6rem 2rem;
  max-width: 80rem;
  margin: 0 auto;
  color: $text-light;

  &__content {
    flex: 2;
    max-width: 37.5rem;

    &-tittle {
      font-size: 2.5rem;
      color: $accent;
      font-family: $font;
      margin-bottom: 1rem;
    }

    &-description {
      font-size: 1.25rem;
      line-height: 1.5;
      text-align: justify;
      color: $text-gray;
      font-family: $font;
      margin-bottom: 1rem;
    }

    &-button {
      background-color: $accent;
      color: #000;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 8px;
      font-size: 1rem;
      cursor: pointer;
      transition: background-color 0.3s ease;

      &:hover {
        background-color: darken($accent, 10%);
      }
    }
  }

  &__image {
    flex: 1;
    display: flex;
    justify-content: center;

    &-img {
      width: 250px;
      height: 250px;
      border-radius: 50%;
      object-fit: cover;
      filter: drop-shadow(0 8px 16px rgba(0, 0, 0, 0.5));
      transition: transform 0.3s ease;

      &:hover {
        transform: scale(1.05);
      }
    }
  }

  @media (max-width: 1024px) {
    gap: 2rem;
    padding: 5rem 2rem;

    &__content {
      &-tittle {
        font-size: 2.2rem;
      }
      &-description {
        font-size: 1.1rem;
      }
    }

    &__image-img {
      width: 220px;
      height: 220px;
    }
  }

  @media (max-width: 768px) {
    flex-direction: column;
    text-align: center;
    padding: 4rem 1.5rem;

    &__content {
      max-width: 90%;

      &-tittle {
        font-size: 2rem;
      }
      &-description {
        font-size: 1rem;
      }
    }

    &__image-img {
      width: 200px;
      height: 200px;
    }
  }

  @media (max-width: 480px) {
    padding: 3rem 1rem;
    gap: 1.5rem;

    &__content {
      &-tittle {
        font-size: 1.75rem;
      }
      &-description {
        font-size: 0.95rem;
      }
      &-button {
        font-size: 0.9rem;
        padding: 0.6rem 1.2rem;
      }
    }

    &__image-img {
      width: 180px;
      height: 180px;
    }
  }
}
</style>
