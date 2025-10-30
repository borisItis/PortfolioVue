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

<style lang="scss" scoped>
$accent-color: #ffd700;
$text-color: #fff;
$text-secondary: #999;

.Hero {
  display: flex;
  align-items: center;
  text-align: center;
  padding: 6rem 2rem;
  gap: 4rem;
  color: $text-color;
  min-height: 100vh;
  font-family: 'Nunito', sans-serif;

  &__content {
    max-width: 37.5rem;
    text-align: left;

    &-tittle {
      font-weight: 700;
      text-align: left;
      margin-bottom: 1rem;
      font-size: 2.8rem;
      line-height: 1.5;

      .Hero__tittle-name {
        color: $accent-color;
        text-shadow: 0 2px 10px rgba(0, 0, 0, 0.4);
      }
    }

    &-description {
      text-align: left;
      margin-bottom: 1.5rem;
      font-size: 1.5rem;
      color: $text-secondary;
    }

    &-link {
      display: flex;
      gap: 1rem;
      margin-top: 1rem;
    }

    &-image {
      flex-shrink: 0;

      &-img {
        width: 22rem;
        border-radius: 2.75rem;
        box-shadow: 0 2.25rem 3.5rem rgba(0, 0, 0, 0.5);
        transition:
          transform 0.3s ease,
          box-shadow 0.3s ease;

        &:hover {
          transform: scale(1.03);
          box-shadow: 0 30px 60px rgba(0, 0, 0, 0.6);
        }
      }
    }
  }

  &__item-icon {
    width: 2.5rem;
    transition:
      transform 0.2s ease,
      filter 0.2s ease;

    &:hover {
      transform: translateY(-3px);
      filter: brightness(1.2);
    }
  }

  @media (max-width: 1024px) {
    padding: 4rem 2rem;
    gap: 2rem;

    &__content-tittle {
      font-size: 2.4rem;
    }

    &__content-description {
      font-size: 1.3rem;
    }

    &__content-image-img {
      width: 18rem;
    }
  }

  @media (max-width: 768px) {
    flex-direction: column;
    text-align: center;

    &__content {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      max-width: 90%;

      &-tittle {
        text-align: center;
        font-size: 2.2rem;
      }

      &-description {
        text-align: center;
        font-size: 1.2rem;
      }
    }

    &__content-image-img {
      width: 16rem;
    }
  }

  @media (max-width: 480px) {
    padding: 3rem 1rem;

    &__content-tittle {
      text-align: center;
      font-size: 1.8rem;
    }

    &__content-description {
      font-size: 1rem;
    }

    &__content-image-img {
      width: 14rem;
      border-radius: 1.5rem;
    }

    &__content-link {
      display: flex;
      justify-content: center;
      gap: 0.5rem;
      flex-direction: row;
      align-items: center;
    }
  }
}
</style>
