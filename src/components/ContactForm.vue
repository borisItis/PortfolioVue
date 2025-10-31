<template>
  <form class="form">
    <input type="text" placeholder="Name" required />
    <input type="email" placeholder="Email" required />
    <textarea placeholder="Message..." required></textarea>
    <button type="submit">Send</button>
  </form>
</template>

<style scoped>
.form {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 2rem;
  min-height: 50vh;
}

.form input,
.form textarea {
  display: block;
  box-sizing: border-box;
  width: 32%;
  padding: 0.8rem 1rem;
  border-radius: 8px;
  border: 1px solid #ccc;
  font-size: 1rem;
  font-family: 'Roboto', sans-serif;
}

.form button {
  align-self: center;
  background-color: #fbff00;
  color: #000;
  border: none;
  padding: 0.6rem 1.5rem;
  border-radius: 6px;
  font-size: 1.2rem;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.form button:hover {
  background-color: #ffff66;
}

@media (max-width: 1024px) {
  .form input,
  .form textarea {
    width: 50%;
  }
}

@media (max-width: 768px) {
  .form input,
  .form textarea {
    width: 70%;
  }
}

@media (max-width: 480px) {
  .form {
    gap: 1.5rem;
  }

  .form input,
  .form textarea {
    width: 90%;
    font-size: 0.95rem;
  }

  .form button {
    width: 30%;
    font-size: 1rem;
    padding: 0.5rem 1rem;
  }
}
</style>
