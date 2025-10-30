<template>
  <header class="header">
    <RouterLink class="header__logo" to="/">
      <img alt="logo" class="header__logo-img" src="../assets/logo1.png" width="125" height="125" />
      <span class="header__text">Boris Bovkunovich</span>
    </RouterLink>
    <nav class="header__navigation">
      <router-link class="header__navigation-link" to="/">Home</router-link>
      <router-link class="header__navigation-link" to="/projects">Projects</router-link>
      <router-link class="header__navigation-link" to="/about">About me</router-link>
      <router-link class="header__navigation-link" to="/contacts">Contacts</router-link>
    </nav>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 0;
  width: 80rem;
}

.header__logo {
  display: flex;
  align-items: center;
  gap: 1rem;
  width: 3rem;
}

.header__logo-img {
  display: block;
  filter: drop-shadow(4px 4px 8px rgb(255, 255, 255));
  max-width: 3rem;
  width: 100%;
  height: 100%;
}

.header__navigation {
  display: flex;
  gap: 2rem;
}

.header__navigation-link {
  font-size: 1.25rem;
  font-family: 'Roboto', sans-serif;
  font-weight: 500;
  text-decoration: none;
  color: #fff;
}

.header__navigation-link:hover {
  color: red;
}

.header__text {
  white-space: nowrap;
  font-size: 1.25rem;
  font-family: 'Roboto', sans-serif;
  font-weight: 500;
  color: #fff;
}
</style>
