<script setup>
import { ref } from 'vue'

const rows = ref([
  { id: 1, resource: 'Переговорная комната №3', date: '09.12.2026', time: '09:00–10:00', status: 'Подтверждено' },
  { id: 2, resource: 'Конференц-зал', date: '10.12.2026', time: '14:00–15:30', status: 'На рассмотрении' },
  { id: 3, resource: 'Рабочее место 12', date: '11.12.2026', time: '10:00–12:00', status: 'Отклонено' },
])

function choose(row) {
  alert(`Выбрано: ${row.resource}, ${row.date}`)
}
</script>

<template>
  <div id="resources" class="card table-card">
    <h2 class="card__title">Мои бронирования</h2>
    <p class="card__hint">Недавние заявки и их статус.</p>

    <div class="table">
      <div class="table__head">
        <span>Ресурс</span>
        <span>Дата</span>
        <span>Время</span>
        <span>Статус</span>
      </div>
      <div class="table__row" v-for="row in rows" :key="row.id">
        <span class="table__cell table__cell--main">{{ row.resource }}</span>
        <span>{{ row.date }}</span>
        <span>{{ row.time }}</span>
        <span>
          <span class="badge" :class="'badge--' + (row.status === 'Подтверждено' ? 'ok' : row.status === 'Отклонено' ? 'no' : 'wait')">
            {{ row.status }}
          </span>
        </span>
      </div>
    </div>

    <button class="btn btn--ghost table__choose" @click="choose(rows[0])">Выбрать</button>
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

.table {
  border: 1px solid var(--line);
  border-radius: 12px;
  overflow: hidden;
}

.table__head,
.table__row {
  display: grid;
  grid-template-columns: 2.2fr 1fr 1.2fr 1.3fr;
  gap: 12px;
  align-items: center;
  padding: 12px 14px;
}

.table__head {
  background: var(--green-100);
  font-size: 12px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--green-900);
}

.table__row {
  border-top: 1px solid var(--line);
  font-size: 14px;
}

.table__cell--main {
  font-weight: 600;
}

.badge {
  display: inline-block;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 600;
  white-space: nowrap;
}

.badge--ok {
  background: var(--green-100);
  color: var(--green-700);
}

.badge--wait {
  background: #fff3d6;
  color: #9a6b00;
}

.badge--no {
  background: #fde8e8;
  color: #b3261e;
}

.table__choose {
  margin-top: 14px;
}

@media (max-width: 620px) {
  .table__head,
  .table__row {
    grid-template-columns: 1fr 1fr;
  }
}
</style>