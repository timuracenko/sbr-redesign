<script setup>
defineEmits(['logout'])
</script>

<template>
  <div class="profile">
    <div class="container profile__wrap">
      <div class="profile__card">
        <div class="profile__avatar">ИИ</div>
        <div>
          <h2 class="profile__name">Иван Иванов</h2>
          <p class="profile__email">example@yandex.ru</p>
        </div>
        <button class="btn btn--primary profile__logout" @click="$emit('logout')">Выход</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.profile {
  padding: 32px 0;
}

.profile__wrap {
  max-width: 720px;
}

.profile__card {
  display: flex;
  align-items: center;
  gap: 16px;
  background: #fff;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08);
  flex-wrap: wrap;
}

.profile__avatar {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: var(--green);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 20px;
}

.profile__name {
  font-size: 20px;
  font-weight: 700;
}

.profile__email {
  color: var(--muted);
  margin-top: 4px;
}

.profile__logout {
  margin-left: auto;
}
</style>