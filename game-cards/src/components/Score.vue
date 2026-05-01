<script setup>
import IconHeart from '../icons/IconHeart.vue'

const { score = '100' } = defineProps({
  score: String,
})
</script>

<template>
  <div class="header__score">
    <span>{{ score }}</span>
    <IconHeart />
  </div>
</template>

<style scoped>
.header__score {
  display: flex;
  align-items: center;
  gap: 10px;

  color: var(--color-accent);
  font-size: 16px;
  font-style: normal;
  font-weight: 700;
  line-height: 150%;

  background: var(--color-accent-light);
  padding: 12px 24px;
  border-radius: 36px;
  box-shadow: 0 0 4px 0 rgba(0, 0, 0, 0.15);
}
</style>