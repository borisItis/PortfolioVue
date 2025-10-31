<template>
  <header class="header">
    <RouterLink class="header__logo" to="/">
      <img alt="logo" class="header__logo-img" src="../assets/logo1.png" width="125" height="125" />
      <span class="header__text">Boris Bovkunovich</span>
    </RouterLink>
    <div class="header__burger" @click="toggleMenu" :class="{ active: menuOpen }">
      <span></span>
      <span></span>
      <span></span>
    </div>
    <nav class="header__navigation" :class="{ open: menuOpen }">
      <router-link class="header__navigation-link" to="/">Home</router-link>
      <router-link class="header__navigation-link" to="/projects">Projects</router-link>
      <router-link class="header__navigation-link" to="/about">About me</router-link>
      <router-link class="header__navigation-link" to="/contacts">Contacts</router-link>
    </nav>
  </header>
</template>

<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}
</script>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  margin: 0 auto;
  position: relative;
  z-index: 1000;
  width: 100%;
  max-width: 90rem;
}

.header__logo {
  display: flex;
  align-items: center;
  gap: 1rem;
  cursor: pointer;
  text-decoration: none !important;
}

.header__logo-img {
  display: block;
  filter: drop-shadow(1px 1px 1px rgba(255, 255, 255, 0.9));
  max-width: 3rem;
  width: 100%;
  height: auto;
}

.header__navigation {
  display: flex;
  align-items: center;
  gap: 2rem;
  transition: all 0.3s ease;
}

.header__navigation-link {
  font-size: 1.25rem;
  font-family: 'Roboto', sans-serif;
  font-weight: 500;
  text-decoration: none;
  color: #fff;
  transition: color 0.2s ease;
}

.header__navigation-link:hover {
  color: #ff0000;
}

.header__text {
  white-space: nowrap;
  font-size: 1.25rem;
  font-family: 'Roboto', sans-serif;
  font-weight: 500;
  color: #fff;
}

.header__burger {
  display: none;
  flex-direction: column;
  justify-content: space-between;
  width: 24px;
  height: 18px;
  cursor: pointer;
}

.header__burger span {
  height: 3px;
  width: 100%;
  background: #fff;
  border-radius: 2px;
  transition: all 0.3s ease;
}

.header__burger.active span:nth-child(1) {
  transform: translateY(7.5px) rotate(45deg);
}
.header__burger.active span:nth-child(2) {
  opacity: 0;
}
.header__burger.active span:nth-child(3) {
  transform: translateY(-7.5px) rotate(-45deg);
}

@media (max-width: 1024px) {
  .header {
    padding: 1rem;
  }

  .header__navigation-link {
    font-size: 1.1rem;
  }
}

@media (max-width: 768px) {
  .header__navigation {
    gap: 1.5rem;
  }

  .header__navigation-link {
    font-size: 1rem;
  }
}

@media (max-width: 600px) {
  .header__burger {
    display: flex;
  }

  .header__navigation {
    position: absolute;
    top: 100%;
    right: 0;
    background-color: rgba(0, 0, 0, 0.95);
    flex-direction: column;
    align-items: flex-start;
    padding: 1rem 2rem;
    gap: 1rem;
    width: 100%;
    transform: translateY(-120%);
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s ease;
  }

  .header__navigation.open {
    transform: translateY(0);
    opacity: 1;
    pointer-events: all;
  }

  .header__navigation-link {
    width: 100%;
    text-align: left;
  }
}
@media (max-width: 480px) {
  .header__burger {
    display: flex;
  }

  .header__navigation {
    position: absolute;
    top: 100%;
    right: 0;
    background-color: rgba(0, 0, 0, 0.95);
    flex-direction: column;
    align-items: flex-end;
    padding: 1rem 2rem;
    gap: 1rem;
    margin-right: 0.75rem;
    border-radius: 1rem;
    width: 65%;
    transform: translateY(-120%);
    opacity: 0;
    pointer-events: none;
    transition: all 0.3s ease;
  }

  .header__navigation.open {
    transform: translateY(0);
    opacity: 1;
    pointer-events: all;
  }

  .header__navigation-link {
    width: 100%;
    text-align: right;
  }
}
</style>
