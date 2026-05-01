<script setup>
import Score from './components/Score.vue'
import Card from './components/Card.vue'
import Button from './components/Button.vue'

const cards = [
  { id: 1, index: '01', original: 'unadmitted', translation: 'непризнанный' },
  { id: 2, index: '02', original: 'armour-piercer', translation: 'бронебойный' },
  { id: 3, index: '03', original: 'stamen', translation: 'тычинка' },
  { id: 4, index: '04', original: 'vino', translation: 'вино' },
  { id: 5, index: '05', original: 'pollination', translation: 'опыление' },
]
</script>

<template>
  <header class="header">
    <div class="container header__container">
      <div class="header__logo">
        ЗАПОМНИ СЛОВО
      </div>
      <Score />
    </div>
  </header>
  <main>
    <section class="game">
      <div class="container game__container">
        <ul class="game__cards">
          <Card v-for="card in cards" :index="card.index" :original="card.original" :translation="card.translation" />
        </ul>
        <Button class="game__button">
          Начать игру
        </Button>
      </div>
    </section>
  </main>
</template>

<style scoped>
.header {
  position: absolute;
  width: 100%;
  padding: 37px 0;
}

.header__container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.header__logo {
  color: var(--color-text-secondary);
  font-size: 16px;
  font-style: normal;
  font-weight: 700;
  line-height: 150%;
  letter-spacing: 1.92px;
}

main {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding-top: 122px;
}

.game {
  padding: 48px 0 65px;
}

.game__cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 66px;
  padding: 0;
  margin: 0;
  list-style: none;
}

.game__button {
  display: block;
  margin: 0 auto;
}
</style>