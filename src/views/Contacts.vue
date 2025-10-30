<template>
  <section class="form">
    <h1 class="form__tittle">Contact me</h1>
    <ContactForm />
  </section>
</template>

<script setup>
import ContactForm from '../components/ContactForm.vue'
</script>

<style scoped>
.form__tittle {
  text-align: center;
  font-size: 2.5rem;
  color: #fbff00;
  font-family: 'Roboto', sans-serif;
  margin-bottom: 1rem;
}
</style>
