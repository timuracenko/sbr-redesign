<script setup>
import { ref } from 'vue'

const resource = ref('Переговорная комната')
const date = ref('')
const timeFrom = ref('09:00')
const timeTo = ref('10:00')
const submitted = ref(false)

function submit() {
  if (!date.value) {
    alert('Выберите дату бронирования')
    return
  }
  submitted.value = true
}
</script>

<template>
  <div id="booking" class="card form">
    <h2 class="card__title">Бронирование</h2>
    <p class="card__hint">Заполните заявку — модератор подтвердит её в течение дня.</p>

    <label class="field">
      <span class="field__label">Ресурс</span>
      <select v-model="resource" class="field__input">
        <option>Переговорная комната</option>
        <option>Конференц-зал</option>
        <option>Рабочее место</option>
        <option>Оборудование</option>
        <option>Мебель</option>
      </select>
    </label>

    <label class="field">
      <span class="field__label">Дата</span>
      <input v-model="date" type="date" class="field__input" />
    </label>

    <div class="form__row">
      <label class="field">
        <span class="field__label">С</span>
        <input v-model="timeFrom" type="time" class="field__input" />
      </label>
      <label class="field">
        <span class="field__label">До</span>
        <input v-model="timeTo" type="time" class="field__input" />
      </label>
    </div>

    <button class="btn btn--primary form__submit" @click="submit">Забронировать</button>

    <div v-if="submitted" class="form__success">
      Заявка принята: {{ resource }}, {{ date }}, {{ timeFrom }}–{{ timeTo }}.
    </div>
  </div>
</template>

<style scoped>
.card {
  background: #fff;
  border: 1px solid var(--line);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  padding: 28px;
}

.card__title {
  font-size: 22px;
  font-weight: 800;
  margin-bottom: 6px;
}

.card__hint {
  color: var(--muted);
  font-size: 14px;
  margin-bottom: 20px;
}

.field {
  display: block;
  margin-bottom: 16px;
}

.field__label {
  display: block;
  font-size: 13px;
  font-weight: 600;
  color: var(--muted);
  margin-bottom: 6px;
}

.field__input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid var(--line);
  border-radius: 10px;
  font-size: 15px;
  font-family: inherit;
  background: var(--green-50);
  color: var(--ink);
}

.form__row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

.form__submit {
  width: 100%;
  margin-top: 6px;
}

.form__success {
  margin-top: 14px;
  padding: 10px 12px;
  border-radius: 10px;
  background: var(--green-100);
  color: var(--green-900);
  font-size: 14px;
}
</style>