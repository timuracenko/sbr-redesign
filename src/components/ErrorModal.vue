<script setup>
defineEmits(['close'])
</script>

<template>
  <div class="modal">
    <div class="modal__backdrop" @click="$emit('close')"></div>
    <div class="modal__box">
      <h2 class="modal__title">Ошибка</h2>
      <p class="modal__text">Неверный запрос. Обратитесь в техподдержку</p>
      <div class="modal__actions">
        <button class="btn btn--primary" @click="$emit('close')">Принять</button>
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
  width: min(380px, 100%);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.25);
  text-align: center;
}

.modal__title {
  font-size: 20px;
  font-weight: 700;
  margin-bottom: 10px;
}

.modal__text {
  color: var(--muted);
  margin-bottom: 20px;
}

.modal__actions {
  display: flex;
  justify-content: center;
}
</style>