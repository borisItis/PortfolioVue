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

input,
textarea {
  display: block;
  box-sizing: border-box;
  width: 32%;
  height: 2.5rem;
  padding: 0.8rem 1rem;
  border-radius: 8px;
  border: 1px solid #ccc;
  font-size: 1rem;
  font-family: 'Roboto', sans-serif;
}
button {
  align-self: center;
  background-color: #fbff00;
  color: #000;
  border: none;
  padding: 0.6rem 1.5rem;
  border-radius: 6px;
  font-size: 1.2rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

button:hover {
  background-color: #fbff00;
}
</style>
