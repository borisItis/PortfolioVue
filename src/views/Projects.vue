<template>
  <section class="projects">
    <h1 class="projects__tittle">My projects</h1>
    <div class="projects__list">
      <ProjectCard
        v-for="project in projects"
        :key="project.id"
        :title="project.title"
        :image="project.image"
        @click="openModal(project)"
      />
    </div>
    <div class="modal-overlay" v-if="selectedProject" @clickself="closeModal">
      <div class="projects__modal-overlay">
        <h2>{{ selectedProject.title }}</h2>
        <p>{{ selectedProject.description }}</p>
        <div class="projects__modal-buttons">
          <a :href="selectedProject.link" target="_blank" class="projects__modal-link">View</a>
          <button @click="closeModal" class="modal-close">Close</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'
import ProjectCard from '../components/ProjectCard.vue'
import HouseImage from '../assets/House.jpg'
import BodyImage from '../assets/bodyShape.jpg'
import BmiImage from '../assets/BMI.jpg'

const projects = [
  {
    id: 1,
    title: 'Inc.House',
    image: HouseImage,
    description:
      'Реплики картин в интерьере, высокое качество на плотной бумаге или льняном холсте.',
    link: 'https://borisitis.github.io/Ink.-House/',
  },
  {
    id: 2,
    title: 'Body Shape Club',
    image: BodyImage,
    description:
      'Ультраинтенсивные тренировки для тех, кто стремится выйти за пределы своих возможностей. Силовые и кардиотренировки высокой интенсивности помогут развить выносливость, мощь и непоколебимую уверенность в себе.',
    link: 'https://borisitis.github.io/Body-Shape/',
  },
  {
    id: 3,
    title: 'BMI Calculator',
    image: BmiImage,
    description:
      'BMI Calculator using JavaScript allows users to input their weight and height to calculate their Body Mass Index (BMI).',
    link: 'https://borisitis.github.io/BMI-Calculator/calculator.html',
  },
]

const selectedProject = ref(null)

const openModal = (project) => {
  selectedProject.value = project
}

const closeModal = () => {
  selectedProject.value = null
}
</script>

<style lang="scss" scoped>
$accent: #fbff00;
$accent-light: #dfe208;
$font: 'Roboto', sans-serif;
$bg-light: #fff;
$shadow: rgba(0, 0, 0, 0.2);
@use 'sass:color';

.projects {
  padding: 6rem 2rem;
  max-width: 90rem;
  margin: 0 auto;

  &__tittle {
    font-size: 2.5rem;
    color: $accent;
    font-family: $font;
    margin: 0 0 2rem 2rem;
  }

  &__list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1.5rem;
  }

  &__modal-overlay {
    background-color: $bg-light;
    width: 90%;
    max-width: 500px;
    max-height: 80vh;
    padding: 2rem;
    border-radius: 8px;
    box-shadow: 0 2px 10px $shadow;
    text-align: center;

    h2 {
      font-size: 1.5rem;
      font-family: $font;
      margin-bottom: 1rem;
    }

    p {
      font-size: 1rem;
      color: #333;
      margin-bottom: 1rem;
      line-height: 1.5;
    }
  }

  &__modal-buttons {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 1rem;
    margin-top: 1.5rem;
  }

  &__modal-link,
  .modal-close {
    display: inline-block;
    margin-top: 1rem;
    padding: 0.5rem 1.5rem;
    background-color: $accent-light;
    color: #000;
    border: none;
    border-radius: 0.25rem;
    cursor: pointer;
    font-size: 1rem;
    line-height: 1.2;
    transition: background-color 0.3s ease;

    &:hover {
      background-color: color.adjust($accent-light, $lightness: -10%);
    }
  }

  .modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
  }

  @media (max-width: 1024px) {
    padding: 5rem 2rem;

    &__tittle {
      font-size: 2.2rem;
      margin-left: 1rem;
    }

    &__modal-overlay {
      padding: 1.5rem;
      max-width: 450px;
    }
  }

  @media (max-width: 768px) {
    padding: 4rem 1.5rem;

    &__tittle {
      font-size: 2rem;
      text-align: center;
      margin-left: 0;
    }

    &__modal-overlay {
      width: 95%;
      padding: 1.25rem;
    }

    &__modal-link,
    .modal-close {
      font-size: 0.95rem;
      padding: 0.5rem 1.25rem;
    }
  }

  @media (max-width: 480px) {
    padding: 3rem 1rem;

    &__tittle {
      font-size: 1.75rem;
    }

    &__list {
      gap: 1rem;
    }

    &__modal-overlay {
      width: 95%;
      padding: 1rem;
      border-radius: 6px;
    }

    &__modal-link,
    .modal-close {
      font-size: 0.9rem;
      padding: 0.4rem 1rem;
    }
  }
}
</style>
