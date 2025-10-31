<template>
  <footer class="footer">
    <p class="copyright">Designed & built by Boris Bovkunovich © {{ new Date().getFullYear() }}</p>
  </footer>
</template>

<style scoped>
.footer {
  padding: 2rem 1rem;
  text-align: center;
  color: #999;
  font-size: 0.875rem;
  font-family: 'Roboto', sans-serif;
  background-color: #0a0a0a;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.footer .copyright {
  margin-top: 1rem;
  color: #999;
  font-size: 0.875rem;
}

@media (max-width: 1024px) {
  .footer {
    font-size: 0.85rem;
  }
}

@media (max-width: 768px) {
  .footer {
    padding: 1.5rem 1rem;
  }
}

@media (max-width: 480px) {
  .footer {
    padding: 1.25rem 0.5rem;
    font-size: 0.75rem;
  }

  .footer .copyright {
    font-size: 0.8rem;
  }
}
</style>
