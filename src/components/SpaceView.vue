<script setup>
import heroImg from '../assets/hero-room.jpg'
import coworkingImg from '../assets/room-coworking.jpg'
import meetingImg from '../assets/room-meeting.png'

defineEmits(['booking', 'newevent'])

const slots = [
  '08.00 - 09.00',
  '09.00 - 10.00',
  '10.00 - 11.00',
  '11.00 - 12.00',
  '12.00 - 13.00',
  '13.00 - 14.00',
  '14.00 - 15.00',
  '15.00 - 16.00',
  '16.00 - 17.00',
  '17.00 - 18.00',
  '18.00 - 19.00',
  '19.00 - 20.00',
]

// Занятые слоты в макете выделены #86AEAA; свободные #DCE7E6
const busy = ['10.00 - 11.00', '11.00 - 12.00', '13.00 - 14.00']

const rooms = [
  {
    name: 'Коворкинг ИРНИТУ',
    timeSlots: slots,
    busy,
    image: coworkingImg,
  },
  {
    name: 'Переговорная ИРНИТУ',
    timeSlots: slots,
    busy: ['13.00 - 14.00', '14.00 - 15.00'],
    image: meetingImg,
  },
]

const weekDays = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс']

// Декабрь 2023: сетка 27..30 (ноябрь), 1..31, 1..7 (январь)
// В макете: 2,3,9,10,16,17,23,24,30,31 — красные (выходные), 13 — выбран (белый на зелёном)
const calendarCells = [
  { d: '27', cls: 'dim' }, { d: '28', cls: 'dim' }, { d: '29', cls: 'dim' }, { d: '30', cls: 'dim' },
  { d: '1' }, { d: '2', w: true }, { d: '3', w: true },
  { d: '4' }, { d: '5' }, { d: '6' }, { d: '7' }, { d: '8' }, { d: '9', w: true }, { d: '10', w: true },
  { d: '11' }, { d: '12' }, { d: '13', sel: true }, { d: '14' }, { d: '15' }, { d: '16', w: true }, { d: '17', w: true },
  { d: '18' }, { d: '19' }, { d: '20' }, { d: '21' }, { d: '22' }, { d: '23', w: true }, { d: '24', w: true },
  { d: '25' }, { d: '26' }, { d: '27' }, { d: '28' }, { d: '29' }, { d: '30', w: true }, { d: '31', w: true },
  { d: '1', cls: 'dim' }, { d: '2', cls: 'dim' }, { d: '3', cls: 'dim' }, { d: '4', cls: 'dim' }, { d: '5', cls: 'dim' }, { d: '6', soft: true }, { d: '7', soft: true },
]

const invites = [
  { title: 'Съёмки в первомайском', time: '10.00 - 12.00', who: 'Иванов И. В.', role: 'Фотограф' },
  { title: 'Съёмки в первомайском', time: '10.00 - 12.00', who: 'Иванов И. В.', role: 'Фотограф' },
]
</script>

<template>
  <div class="space">
    <header class="space__hero">
      <div
        class="space__hero-bg"
        :style="{ backgroundImage: 'linear-gradient(180deg, rgba(0,0,0,0.25), rgba(0,0,0,0.6)), url(' + heroImg + ')' }"
      ></div>
      <div class="container space__hero-body">
        <div class="brand">
          <span class="brand__mark">
            <svg viewBox="0 0 24 24" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 20h9" /><path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z" />
            </svg>
          </span>
          <span class="brand__name">СБР</span>
          <span class="brand__title">Сервис бронирования ресурсов</span>
        </div>
        <div class="space__cta">
          <button class="btn btn--white">Вход</button>
          <button class="btn btn--outline">Регистрация</button>
        </div>
        <p class="space__lead">
          Рыбатекст используется дизайнерами, проектировщиками и фронтендерами, когда нужно
          быстро заполнить макеты или прототипы содержимым. Это тестовый контент, который не
          должен нести никакого смысла, лишь показать наличие самого текста или
          продемонстрировать типографику в деле.
        </p>
      </div>
    </header>

    <div class="container space__body">
      <div class="space__rooms">
        <article v-for="room in rooms" :key="room.name" class="room">
          <div class="room__tabs">
            <span class="room__tab room__tab--active">Фото</span>
            <span class="room__tab">Информация</span>
          </div>
          <img class="room__img" :src="room.image" :alt="room.name" />
          <div class="room__info">
            <h3 class="room__name">{{ room.name }}</h3>
            <div class="room__grid">
              <button
                v-for="s in room.timeSlots"
                :key="s"
                class="slot"
                :class="{ 'slot--busy': room.busy.includes(s) }"
              >
                {{ s }}
              </button>
            </div>
            <div class="room__actions">
              <button class="btn btn--primary" @click="$emit('booking')">Забронировать</button>
              <button class="btn btn--ghost">Подробнее</button>
            </div>
          </div>
        </article>
      </div>

      <aside class="side">
        <div class="panel">
          <div class="calendar">
            <div class="calendar__head">
              <button class="calendar__arrow">‹</button>
              <span class="calendar__month">Декабрь 2023</span>
              <button class="calendar__arrow">›</button>
            </div>
            <div class="calendar__week">
              <span v-for="d in weekDays" :key="d" class="calendar__day">{{ d }}</span>
            </div>
            <div class="calendar__grid">
              <span
                v-for="(c, i) in calendarCells"
                :key="i"
                class="calendar__cell"
                :class="{
                  'calendar__cell--dim': c.cls === 'dim',
                  'calendar__cell--weekend': c.w,
                  'calendar__cell--soft': c.soft,
                  'calendar__cell--sel': c.sel,
                }"
              >
                {{ c.d }}
              </span>
            </div>
          </div>
        </div>

        <div class="panel">
          <h3 class="panel__title">Активные приглашения</h3>
          <div v-for="(inv, i) in invites" :key="i" class="invite">
            <div class="invite__title">{{ inv.title }}</div>
            <div class="invite__meta">
              <span class="chip chip--busy">{{ inv.time }}</span>
              <span class="chip chip--busy">{{ inv.who }}</span>
              <span class="chip chip--busy">{{ inv.role }}</span>
            </div>
            <div class="invite__actions">
              <button class="btn btn--primary btn--sm" @click="$emit('newevent')">Подробнее</button>
              <button class="btn btn--ghost btn--sm">Отклонить</button>
            </div>
          </div>
        </div>
      </aside>
    </div>
  </div>
</template>

<style scoped>
.space__hero {
  position: relative;
  color: #fff;
  overflow: hidden;
}

.space__hero-bg {
  position: absolute;
  inset: 0;
  background: center / cover no-repeat;
}

.space__hero-body {
  position: relative;
  z-index: 2;
  padding: 90px 0 70px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
  flex-wrap: wrap;
}

.brand__mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 46px;
  height: 46px;
  border-radius: 10px;
  background: #fff;
  color: var(--green-dark);
}

.brand__name {
  font-size: 30px;
  font-weight: 800;
  letter-spacing: 0.02em;
}

.brand__title {
  font-size: 20px;
  font-weight: 700;
  margin-left: 4px;
}

.space__cta {
  display: flex;
  gap: 14px;
  margin: 26px 0 18px;
}

.space__lead {
  max-width: 820px;
  font-size: 15px;
  line-height: 1.65;
  color: rgba(255, 255, 255, 0.92);
}

.space__body {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 28px;
  padding: 32px 0;
  align-items: start;
}

.space__rooms {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.room {
  background: #fff;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
}

.room__tabs {
  display: flex;
  gap: 4px;
  padding: 10px 16px 0;
}

.room__tab {
  padding: 8px 14px;
  font-size: 14px;
  color: var(--muted);
  border-bottom: 2px solid transparent;
}

.room__tab--active {
  color: var(--ink);
  font-weight: 600;
  border-bottom-color: var(--green);
}

.room__img {
  width: 100%;
  height: 240px;
  object-fit: cover;
  display: block;
}

.room__info {
  padding: 16px;
}

.room__name {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 14px;
}

.room__grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
  margin-bottom: 16px;
}

.slot {
  padding: 8px 6px;
  font-size: 12px;
  text-align: center;
  border-radius: var(--radius);
  background: var(--green-soft);
  color: #000;
}

.slot--busy {
  background: var(--green-busy);
  color: #fff;
}

.room__actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.side {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.panel {
  background: #fff;
  border-radius: 10px;
  padding: 18px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
}

.panel__title {
  font-size: 16px;
  font-weight: 700;
  margin-bottom: 12px;
}

.calendar__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.calendar__month {
  font-weight: 700;
  font-size: 15px;
}

.calendar__arrow {
  font-size: 20px;
  line-height: 1;
  padding: 2px 10px;
  color: var(--ink);
}

.calendar__week,
.calendar__grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
  text-align: center;
}

.calendar__week {
  margin-bottom: 4px;
}

.calendar__day {
  font-size: 12px;
  font-weight: 700;
  color: var(--green-dark);
  padding: 4px 0;
}

.calendar__cell {
  font-size: 12px;
  padding: 6px 0;
  border-radius: 4px;
  color: #000;
}

.calendar__cell--dim {
  color: #aaa;
}

.calendar__cell--weekend {
  color: var(--red);
}

.calendar__cell--soft {
  color: var(--red-soft);
}

.calendar__cell--sel {
  background: var(--green);
  color: #fff;
  font-weight: 700;
}

.invite {
  padding: 12px 0;
  border-top: 1px solid var(--green-soft);
}

.invite__title {
  font-weight: 600;
  margin-bottom: 8px;
}

.invite__meta {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  margin-bottom: 10px;
}

.chip {
  display: inline-block;
  padding: 3px 10px;
  border-radius: 999px;
  font-size: 12px;
  background: var(--green-busy);
  color: #fff;
}

.invite__actions {
  display: flex;
  gap: 10px;
}

.btn--sm {
  padding: 6px 12px;
  font-size: 13px;
}

@media (max-width: 980px) {
  .space__body {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .room__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>