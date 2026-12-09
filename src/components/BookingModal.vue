<script setup>
import { ref } from 'vue'

const emit = defineEmits(['close', 'error'])

const title = ref('Бронирование')
const eventName = ref('')
const timeSlots = [
  '08.00 - 09.00', '09.00 - 10.00', '10.00 - 11.00', '11.00 - 12.00',
  '12.00 - 13.00', '13.00 - 14.00', '14.00 - 15.00', '15.00 - 16.00',
  '16.00 - 17.00', '17.00 - 18.00', '18.00 - 19.00', '19.00 - 20.00',
]
const selected = ref('')
const people = ['Иван Иванов', 'Елена Иванова']
const comment = ref('')

function submit() {
  if (!eventName.value || !selected.value) {
    emit('error')
    return
  }
  emit('close')
}
</script>

<template>
  <div class="modal">
    <div class="modal__backdrop" @click="$emit('close')"></div>
    <div class="modal__box">
      <h2 class="modal__title">{{ title }}</h2>

      <label class="field">
        <span class="field__label">Мероприятие</span>
        <div class="field__select">
          <input v-model="eventName" placeholder="Выберите мероприятие" />
          <span class="field__caret">▾</span>
        </div>
        <span class="field__line"></span>
      </label>

      <span class="field__label">Выберите время мероприятия</span>
      <div class="slots">
        <button
          v-for="s in timeSlots"
          :key="s"
          class="slot"
          :class="{ 'slot--sel': selected === s }"
          @click="selected = s"
        >
          {{ s }}
        </button>
      </div>

      <label class="field">
        <span class="field__label">Ответственные лица</span>
        <div class="field__chips">
          <span v-for="p in people" :key="p" class="chip">{{ p }}</span>
          <button class="chip chip--add">＋</button>
        </div>
        <span class="field__line"></span>
      </label>

      <label class="field">
        <span class="field__label">Дополнительная информация</span>
        <input v-model="comment" class="field__input" placeholder="Добавить комментарий" />
        <span class="field__line"></span>
      </label>

      <div class="modal__actions">
        <button class="btn btn--primary" @click="submit">Забронировать</button>
        <button class="btn btn--ghost" @click="$emit('close')">Отмена</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.modal__backdrop {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.35);
}

.modal__box {
  position: relative;
  background: var(--bg);
  border-radius: 12px;
  padding: 24px;
  width: min(480px, 100%);
  max-height: 92vh;
  overflow: auto;
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.25);
}

.modal__title {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 16px;
}

.field {
  display: block;
  margin-bottom: 16px;
}

.field__label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: var(--ink);
  margin: 12px 0 6px;
}

.field__select {
  display: flex;
  align-items: center;
  gap: 8px;
}

.field__select input,
.field__input {
  border: 0;
  outline: 0;
  background: transparent;
  flex: 1;
  font-size: 14px;
  color: var(--placeholder);
  padding: 4px 0;
}

.field__caret {
  color: var(--muted);
}

.field__line {
  display: block;
  height: 1px;
  background: var(--ink);
  margin-top: 2px;
}

.slots {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  margin: 8px 0 12px;
}

.slot {
  padding: 8px 4px;
  font-size: 12px;
  text-align: center;
  border-radius: var(--radius);
  background: var(--green-soft);
  color: #000;
}

.slot--sel {
  background: var(--green);
  color: #fff;
}

.field__chips {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.chip {
  padding: 5px 12px;
  border-radius: 999px;
  font-size: 13px;
  background: var(--green-busy);
  color: #fff;
}

.chip--add {
  background: var(--green-soft);
  color: var(--ink);
}

.modal__actions {
  display: flex;
  gap: 12px;
  margin-top: 20px;
}
</style>