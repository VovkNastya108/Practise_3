<script setup>
defineProps({
  msg: String
})
</script>

<template>
  <div class="card">
    <h1>{{ msg }}</h1>
    <div class="info">
      <p><strong>Спеціальність:</strong> Кібербезпека</p>
      <p><strong>Курс:</strong> 4</p>
      <p><strong>Група:</strong> 1БС-22б </p>
      <p><strong>ПІБ:</strong>Вовк Анастасія</p>
    </div>
  </div>
</template>

<style scoped>
.card {
  padding: 2em;
}

.info {
  margin-top: 1em;
  text-align: left;
}

.info p {
  margin: 0.5em 0;
}
</style>
