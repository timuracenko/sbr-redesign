<script setup>
import { ref } from 'vue'
</script>

<template>
  <header class="header">
    <div class="container header__inner">
      <a class="logo" href="#">
        <span class="logo__mark">СБР</span>
        <span class="logo__text">Сервис бронирования ресурсов</span>
      </a>
      <nav class="nav">
        <a href="#booking">Бронирование</a>
        <a href="#resources">Ресурсы</a>
        <a href="#about">О сервисе</a>
      </nav>
      <div class="header__actions">
        <button class="btn btn--outline btn--sm">Вход</button>
        <button class="btn btn--primary btn--sm">Регистрация</button>
      </div>
    </div>
  </header>
</template>

<style scoped>
.header {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10;
  padding: 24px 0;
  color: #fff;
}

.header__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  flex-wrap: wrap;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo__mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: #fff;
  color: var(--green-900);
  font-weight: 800;
  font-size: 16px;
  letter-spacing: 0.02em;
}

.logo__text {
  font-size: 17px;
  font-weight: 700;
}

.nav {
  display: flex;
  gap: 24px;
}

.nav a {
  font-size: 15px;
  opacity: 0.9;
}

.nav a:hover {
  opacity: 1;
  text-decoration: underline;
  text-underline-offset: 6px;
}

.header__actions {
  display: flex;
  gap: 12px;
}

.btn--sm {
  padding: 8px 18px;
  font-size: 14px;
}

@media (max-width: 720px) {
  .nav {
    display: none;
  }
}
</style>