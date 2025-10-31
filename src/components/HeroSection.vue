<template>
  <section class="Hero">
    <div class="Hero__content">
      <h1 class="Hero__content-tittle">Hello, I'm <span class="Hero__tittle-name">Boris</span></h1>
      <p class="Hero_content-description">
        He crafts responsive websites where technologies meet creativity
      </p>
      <div class="Hero__content-link">
        <a
          href="https://github.com/borisItis"
          target="_blank"
          rel="noopener"
          class="Hero__content-item"
        >
          <img src="../assets/github.png" class="Hero__item-icon" alt="" />
        </a>
        <a
          href="https://www.linkedin.com/in/boris-bovkunovich-06b989371/"
          target="_blank"
          rel="noopener"
          class="Hero__content-item"
        >
          <img src="../assets/linkedin.png" class="Hero__item-icon" alt="" />
        </a>
        <a
          href="https://www.instagram.com/boris.gitignore/"
          target="_blank"
          rel="noopener"
          class="Hero__item-icon"
        >
          <img src="../assets/instagram.svg" class="Hero__item-icon" alt="" />
        </a>
      </div>
    </div>
    <div class="Hero__content-image">
      <img src="../assets/HeroImage.jpg" class="Hero__content-image-img" alt="Boris Bovkunovich" />
    </div>
  </section>
</template>

<style scoped>
.Hero {
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 6rem 2rem;
  gap: 4rem;
  color: #fff;
  min-height: 100vh;
  font-family: 'Nunito', sans-serif;
}

.Hero__content {
  max-width: 37.5rem;
  text-align: left;
}

.Hero__content-tittle {
  font-weight: 700;
  text-align: left;
  margin-bottom: 1rem;
  font-size: 3rem;
  line-height: 1.5;
}

.Hero__tittle-name {
  color: #ffd700;
  text-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
}

.Hero_content-description {
  text-align: left;
  margin-bottom: 1.5rem;
  font-size: 1.25rem;
  line-height: 1.5;
  letter-spacing: 2px;
  font-weight: 400;
  color: #999;
}

.Hero__content-link {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

.Hero__content-image {
  flex-shrink: 0;
}

.Hero__content-image-img {
  width: 22rem;
  border-radius: 2.75rem;
  box-shadow: 0 2.25rem 3.5rem rgba(0, 0, 0, 0.5);
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
}

.Hero__content-image-img:hover {
  transform: scale(1.03);
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.6);
}

.Hero__item-icon {
  width: 2.7rem;
  transition:
    transform 0.2s ease,
    filter 0.2s ease;
}

.Hero__item-icon:hover {
  transform: translateY(-3px);
  filter: brightness(1.2);
}

@media (max-width: 1024px) {
  .Hero {
    padding: 4rem 2rem;
    gap: 2rem;
  }

  .Hero__content-tittle {
    text-align: left;
    font-size: 2.4rem;
  }

  .Hero__content-description {
    text-align: left;
    font-size: 1.3rem;
  }

  .Hero__content-image-img {
    width: 18rem;
  }
}

@media (max-width: 768px) {
  .Hero {
    flex-direction: column;
    text-align: center;
  }

  .Hero__content {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    max-width: 90%;
  }

  .Hero__content-tittle {
    text-align: center;
    font-size: 2.2rem;
  }

  .Hero_content-description {
    text-align: center;
    font-size: 1.2rem;
  }

  .Hero__content-image-img {
    width: 16rem;
  }
}

@media (max-width: 480px) {
  .Hero {
    padding: 3rem 1rem;
  }

  .Hero__content-tittle {
    text-align: center;
    font-size: 1.8rem;
  }

  .Hero_content-description {
    text-align: center;
    font-size: 1rem;
  }

  .Hero__content-image-img {
    width: 14rem;
    border-radius: 1.5rem;
  }

  .Hero__content-link {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    flex-direction: row;
    align-items: center;
  }
}
</style>
