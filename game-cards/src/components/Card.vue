<template>
  <li class="game__card card" :class="{ flip, fail, success, finished }">
    <div class="card__front">
      <div class="card__inner">
        <p class="card__num">{{ props.index }}</p>
        <p class="card__value card__value--original">
          {{ props.original }}
        </p>
        <div class="card__bottom-line">
          <button class="card__flip-btn" @click="flipCard">
            ПЕРЕВЕНУТЬ
          </button>
        </div>
      </div>
    </div>
    <div class="card__back">
      <div class="card__inner">
        <p class="card__num">{{ props.index }}</p>
        <div class="card__status status">
          <IconSuccess class="status--success" />
          <IconFail class="status--fail" />
        </div>
        <p class="card__value card__value--translated">
          {{ props.translation }}
        </p>
        <div class="card__bottom-line">
          <div class="card__choose-result">
            <button class="card__result-btn" @click="setStatus('fail')">
              <IconFail />
            </button>
            <button class="card__result-btn" @click="setStatus('success')">
              <IconSuccess />
            </button>
          </div>
          <p class="card__finished">
            ЗАВЕРШЕНО
          </p>
        </div>
      </div>
    </div>
  </li>
</template>

<script setup>
import { ref } from 'vue'
import IconSuccess from '../icons/IconSuccess.vue'
import IconFail from '../icons/IconFail.vue'

const props = defineProps({
  index: String,
  original: String,
  translation: String
})

const flip = ref(false)
const fail = ref(false)
const success = ref(false)
const finished = ref(false)

function flipCard() {
  flip.value = true
}

function setStatus(status) {
  if (status === 'fail') {
    fail.value = true
    success.value = false
  } else {
    success.value = true
    fail.value = false
  }
  finished.value = true
}
</script>

<style scoped>
.card {
  position: relative;
  flex: 0 0 calc(100% / 4 - 81px);
  height: 376px;
  transform-style: preserve-3d;
  transition: transform .7s ease-in-out;
}

.card__front,
.card__back {
  position: absolute;
  height: 100%;
  width: 100%;
  background: var(--color-white);
  padding: 28px 19px;
  border-radius: 16px;
  box-shadow: 0 0 16px 0 rgba(0, 0, 0, 0.10);
  backface-visibility: hidden;
}

.card__back {
  transform: rotateY(180deg);
}

.flip {
  transform: rotateY(180deg);
}

.card__inner {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  padding: 16px;
  border: 1px solid var(--color-accent-light);
  border-radius: 12px;
}

.card__num {
  position: absolute;
  top: -8px;
  left: 16px;
  color: var(--color-black);
  font-size: 14px;
  font-style: normal;
  font-weight: 400;
  line-height: 1;
  background-color: var(--color-white);
  margin: 0;
}

.card__value {
  color: var(--color-black);
  font-size: 18px;
  font-style: normal;
  font-weight: 400;
  line-height: 1;
  margin: 0;
  text-align: center;
  hyphens: auto;
}

.card__bottom-line {
  position: absolute;
  left: 50%;
  bottom: -9px;
  transform: translateX(-50%);
  background-color: var(--color-white);
  padding: 0 4px;
}

.card__flip-btn,
.card__finished {
  color: var(--color-text-secondary);
  font-size: 12px;
  font-style: normal;
  font-weight: 700;
  line-height: 150%;
  letter-spacing: 1.44px;
  margin: 0;
}

.card__result-btn,
.card__flip-btn {
  background-color: transparent;
  padding: 0;
  border: 0;
  outline: 0;
  cursor: pointer;
}

.card__status {
  display: flex;
  position: absolute;
  top: -20px;
  left: 50%;
  transform: translateX(-50%);
  background-color: var(--color-white);
}

.card__status svg {
  display: none;
  width: 36px;
  height: auto;
}

.card.fail .status--fail,
.card.success .status--success {
  display: block;
}

.card__choose-result {
  display: flex;
  justify-content: center;
  gap: 32px;
  padding: 0 5px;
}

.card__result-btn {
  font-size: 0;
  padding: 2px;
}

.card__result-btn svg {
  width: 20px;
  height: auto;
}

.card__finished {
  display: none;
}

.card.finished .card__choose-result {
  display: none;
}

.card.finished .card__finished {
  display: block;
}
</style>
