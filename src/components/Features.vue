<script setup>
const features = [
  { title: 'Пространства', text: 'Переговорные, конференц-залы и зоны для работы — бронируйте на нужное время.' },
  { title: 'Оборудование', text: 'Проекторы, камеры, ноутбуки и другая техника для встреч и мероприятий.' },
  { title: 'Мебель', text: 'Дополнительные столы, стулья и мебель для собраний — в пару кликов.' },
  { title: 'Прозрачность', text: 'Статус заявки виден сразу: подтверждена, на рассмотрении или отклонена.' },
]
</script>

<template>
  <section id="about" class="features">
    <div class="container">
      <h2 class="features__title">Что можно забронировать</h2>
      <p class="features__subtitle">
        Всё, что нужно команде для работы: от переговорной до проектора.
      </p>
      <div class="features__grid">
        <div class="feature" v-for="f in features" :key="f.title">
          <h3 class="feature__title">{{ f.title }}</h3>
          <p class="feature__text">{{ f.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.features {
  background: var(--green-100);
  padding: 56px 0;
}

.features__title {
  font-size: 28px;
  font-weight: 800;
  margin-bottom: 8px;
}

.features__subtitle {
  color: var(--muted);
  margin-bottom: 28px;
}

.features__grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.feature {
  background: #fff;
  border-radius: var(--radius);
  padding: 22px;
  box-shadow: var(--shadow);
}

.feature__title {
  font-size: 17px;
  font-weight: 700;
  color: var(--green-900);
  margin-bottom: 8px;
}

.feature__text {
  font-size: 14px;
  line-height: 1.55;
  color: var(--muted);
}
</style>