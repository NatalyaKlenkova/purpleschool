<script setup>
let date = new Date();
let formatter = new Intl.DateTimeFormat("ru-RU", {
  day: "2-digit",
  month: "2-digit",
  year: "2-digit",
});
let formatted = formatter.format(date);
</script>

<template>
  <main>
    <section>
      <div class="container">
        <p class="date">
          Текущая дата: <span>{{ formatted }}</span>
        </p>
      </div>
    </section>
  </main>
</template>

<style>
:root {
  --main-bg: linear-gradient(144deg, #fff 15.49%, #b4ffe9 41.87%, #fff 95.23%);
}
</style>
<style scoped>
main {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  font-family: var(--font-family);
}

section {
  width: 100%;
}

.container {
  max-width: calc(var(--c) + var(--p) * 2);
  width: auto;
  padding: 0 var(--p);
  margin: 0 auto;
}

.date {
  font-size: 2.8em;
  line-height: 1.3;
  font-weight: 700;
  margin: 0;
  text-align: center;
}

.date span {
  font-weight: 400;
}
</style>
