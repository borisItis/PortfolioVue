<template>
  <section class="form">
    <h1 class="form__tittle">Contact me</h1>
    <ContactForm />
  </section>
</template>

<script setup>
import ContactForm from '../components/ContactForm.vue'
</script>

<style lang="scss" scoped>
$accent: #fbff00;
$font: 'Roboto', sans-serif;

.form__tittle {
  text-align: center;
  font-size: 2.5rem;
  color: $accent;
  font-family: $font;
  margin-bottom: 1rem;

  @media (max-width: 1024px) {
    font-size: 2.2rem;
  }

  @media (max-width: 768px) {
    font-size: 2rem;
  }

  @media (max-width: 480px) {
    font-size: 1.75rem;
  }
}
</style>
