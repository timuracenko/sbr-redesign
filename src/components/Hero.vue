<script setup>
</script>

<template>
  <section class="hero">
    <div class="hero__bg">
      <div class="hero__light"></div>
    </div>
    <div class="container hero__inner">
      <div class="hero__content">
        <div class="brand">
          <span class="brand__mark">
            <svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M12 20h9" />
              <path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z" />
            </svg>
          </span>
          <span class="brand__name">СБР</span>
        </div>
        <h1 class="hero__title">Сервис бронирования ресурсов</h1>
        <p class="hero__subtitle">
          Ресурсы: инструменты, оборудование, пространства и мебель. Неделя, когда можно
          быстро заполнить заявку и получить подтверждение. Это значительно упрощает процесс
          и делает его более прозрачным. Удобный интерфейс и поддержка.
        </p>
        <div class="hero__actions">
          <button class="btn btn--primary">Вход</button>
          <button class="btn btn--outline">Регистрация</button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 620px;
  display: flex;
  align-items: center;
  color: #fff;
  background: var(--green-950);
  overflow: hidden;
}

.hero__bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(120% 90% at 70% 10%, #1f6b52 0%, transparent 60%),
    linear-gradient(135deg, #0c3127 0%, #12463a 55%, #0e3b2e 100%);
}

.hero__light {
  position: absolute;
  left: 8%;
  bottom: 6%;
  width: 56%;
  height: 46%;
  background: radial-gradient(closest-side, rgba(255, 238, 200, 0.18), transparent 70%);
  filter: blur(8px);
}

.hero__inner {
  position: relative;
  z-index: 2;
  padding: 160px 0 80px;
}

.hero__content {
  max-width: 640px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 22px;
}

.brand__mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 46px;
  height: 46px;
  border-radius: 12px;
  background: #fff;
  color: var(--green-900);
}

.brand__name {
  font-size: 22px;
  font-weight: 800;
  letter-spacing: 0.04em;
}

.hero__title {
  font-size: clamp(32px, 5vw, 52px);
  line-height: 1.1;
  font-weight: 800;
  margin-bottom: 18px;
}

.hero__subtitle {
  font-size: 16px;
  line-height: 1.65;
  color: rgba(255, 255, 255, 0.82);
  max-width: 540px;
  margin-bottom: 32px;
}

.hero__actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}
</style>