<template>
  <form class="form">
    <input type="text" placeholder="Name" required />
    <input type="email" placeholder="Email" required />
    <textarea placeholder="Message..." required></textarea>
    <button type="submit">Send</button>
  </form>
</template>

<style lang="scss" scoped>
$form-width: 32%;
$main-color: #fbff00;
$border-color: #ccc;
$font: 'Roboto', sans-serif;

.form {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  min-height: 50vh;

  input,
  textarea {
    display: block;
    box-sizing: border-box;
    width: $form-width;
    padding: 0.8rem 1rem;
    border-radius: 8px;
    border: 1px solid $border-color;
    font-size: 1rem;
    font-family: $font;
  }

  button {
    align-self: center;
    background-color: $main-color;
    color: #000;
    border: none;
    padding: 0.6rem 1.5rem;
    border-radius: 6px;
    font-size: 1.2rem;
    cursor: pointer;
    transition: background-color 0.3s ease;

    &:hover {
      background-color: lighten($main-color, 10%);
    }
  }

  @media (max-width: 1024px) {
    input,
    textarea {
      width: 50%;
    }
  }

  @media (max-width: 768px) {
    input,
    textarea {
      width: 70%;
    }
  }

  @media (max-width: 480px) {
    gap: 1.5rem;

    input,
    textarea {
      width: 90%;
      font-size: 0.95rem;
    }

    button {
      width: 30%;
      font-size: 1rem;
      padding: 0.5rem 1rem;
    }
  }
}
</style>
