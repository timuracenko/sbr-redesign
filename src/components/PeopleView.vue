<script setup>
import avatar1 from '../assets/avatar-1.jpg'
import avatar2 from '../assets/avatar-2.jpg'

defineEmits(['newevent'])

const people = [
  { name: 'Иван Иванов', role: 'Фотограф', desc: 'Высококачественная видеосъёмка и аэросъёмка: доступные цены, профессиональное оборудование и опытные специалисты', photo: avatar1 },
  { name: 'Анастасия Ремогузина', role: 'Фотограф', desc: 'Высококачественная видеосъёмка и аэросъёмка: доступные цены, профессиональное оборудование и опытные специалисты', photo: avatar2 },
]

const cards = []
for (let i = 0; i < 4; i++) {
  cards.push(...people.map((p, j) => ({ ...p, key: i * 10 + j, name: i % 2 === 0 ? p.name : (j === 0 ? p.name : p.name) })))
}
</script>

<template>
  <div class="people">
    <div class="container">
      <div class="people__toolbar">
        <div class="people__search search">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.3-4.3"/></svg>
          <input placeholder="Поиск" />
        </div>
        <div class="people__sort sort">
          <svg viewBox="0 0 24 24" width="16" height="16" fill="currentColor"><path d="M3 5h18l-7 8v6l-4 2v-8L3 5z"/></svg>
          <span>По алфавиту</span>
          <svg viewBox="0 0 24 24" width="14" height="14" fill="currentColor"><path d="M6 9l6 6 6-6H6z"/></svg>
        </div>
        <button class="btn btn--ghost people__add" @click="$emit('newevent')">Добавить</button>
      </div>

      <div class="people__grid">
        <article v-for="card in cards" :key="card.key" class="person">
          <div class="person__photo">
            <img :src="card.photo" :alt="card.name" />
            <span class="person__role">{{ card.role }}</span>
          </div>
          <div class="person__body">
            <h3 class="person__name">{{ card.name }}</h3>
            <p class="person__desc">{{ card.desc }}</p>
            <div class="person__actions">
              <button class="btn btn--primary btn--sm" @click="$emit('newevent')">Пригласить</button>
              <button class="btn btn--ghost btn--sm">Подробнее</button>
            </div>
          </div>
        </article>
      </div>
    </div>
  </div>
</template>

<style scoped>
.people {
  padding: 32px 0;
}

.people__toolbar {
  display: flex;
  gap: 14px;
  align-items: center;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.search,
.sort {
  display: flex;
  align-items: center;
  gap: 8px;
  background: var(--bg);
  border-radius: var(--radius);
  padding: 9px 14px;
  color: var(--placeholder);
}

.search input {
  border: 0;
  outline: 0;
  background: transparent;
  font-size: 14px;
  color: var(--ink);
  min-width: 180px;
}

.sort {
  background: var(--bg);
  color: var(--ink);
  font-size: 14px;
}

.people__add {
  margin-left: auto;
}

.people__grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.person {
  background: #fff;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
}

.person__photo {
  position: relative;
  height: 180px;
  background: var(--green-soft);
}

.person__photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.person__role {
  position: absolute;
  left: 12px;
  bottom: 12px;
  background: rgba(0, 0, 0, 0.55);
  color: #fff;
  font-size: 12px;
  padding: 4px 10px;
  border-radius: 999px;
}

.person__body {
  padding: 16px;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.person__name {
  font-size: 18px;
  font-weight: 700;
  margin-bottom: 8px;
}

.person__desc {
  font-size: 14px;
  line-height: 1.55;
  color: var(--muted);
  margin-bottom: 16px;
}

.person__actions {
  display: flex;
  gap: 10px;
  margin-top: auto;
}

.btn--sm {
  padding: 6px 12px;
  font-size: 13px;
}
</style>