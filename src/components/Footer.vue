<template>
  <footer class="footer">
    <p class="copyright">Designed & built by Boris Bovkunovich ©2024</p>
  </footer>
</template>

<style lang="scss" scoped>
$gray: #999;
$white: #fff;
$accent: #ffd700;

.footer {
  padding: 2rem 1rem;
  text-align: center;
  color: $gray;
  font-size: 0.875rem;
  font-family: 'Roboto', sans-serif;
  background-color: #0a0a0a;
  border-top: 1px solid rgba(255, 255, 255, 0.1);

  .copyright {
    margin-top: 1rem;
    color: $gray;
    font-size: 0.875rem;
  }

  @media (max-width: 1024px) {
    font-size: 0.85rem;
  }

  @media (max-width: 768px) {
    padding: 1.5rem 1rem;
  }

  @media (max-width: 480px) {
    padding: 1.25rem 0.5rem;
    font-size: 0.75rem;

    .copyright {
      font-size: 0.8rem;
    }
  }
}
</style>
