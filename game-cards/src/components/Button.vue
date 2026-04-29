<script setup></script>

<template>
  <button class="main-btn">
    <slot></slot>
  </button>
</template>

<style scoped>
.main-btn {
  min-width: 335px;
  color: var(--color-white);
  font-family: var(--font);
  font-size: 24px;
  font-style: normal;
  font-weight: 400;
  line-height: 36px;

  background: var(--color-accent);
  padding: 16px 10px;
  border-radius: 100px;
  border: 0;
  cursor: pointer;
  transition: var(--transition);
}

@media (min-width: 769px) {
  .main-btn:hover {
    background: var(--color-accent-dark);
  }
}
</style>
