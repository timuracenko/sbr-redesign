<template>
  <footer class="footer">
    <div class="container footer__inner">
      <div class="footer__brand">
        <span class="footer__mark">СБР</span>
        <span>Сервис бронирования ресурсов</span>
      </div>
      <div class="footer__links">
        <a href="#booking">Бронирование</a>
        <a href="#resources">Ресурсы</a>
        <a href="#about">О сервисе</a>
      </div>
      <div class="footer__copy">© 2026 СБР</div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--green-950);
  color: #fff;
  padding: 28px 0;
}

.footer__inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.footer__brand {
  display: flex;
  align-items: center;
  gap: 12px;
  font-weight: 600;
}

.footer__mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 10px;
  background: #fff;
  color: var(--green-900);
  font-weight: 800;
}

.footer__links {
  display: flex;
  gap: 20px;
}

.footer__links a {
  opacity: 0.85;
}

.footer__links a:hover {
  opacity: 1;
  text-decoration: underline;
  text-underline-offset: 5px;
}

.footer__copy {
  opacity: 0.7;
  font-size: 14px;
}
</style>