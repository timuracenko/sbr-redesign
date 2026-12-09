<script setup>
defineProps({
  items: { type: Array, required: true },
  active: { type: String, required: true },
})
defineEmits(['change'])
</script>

<template>
  <nav class="nav">
    <button
      v-for="item in items"
      :key="item.id"
      class="nav__item"
      :class="{ 'nav__item--active': item.id === active }"
      @click="$emit('change', item.id)"
    >
      {{ item.label }}
    </button>
  </nav>
</template>

<style scoped>
.nav {
  position: sticky;
  bottom: 0;
  left: 0;
  right: 0;
  display: flex;
  justify-content: center;
  gap: 8px;
  background: var(--nav-dark);
  padding: 12px 16px;
  z-index: 30;
}

.nav__item {
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  padding: 10px 22px;
  border-radius: var(--radius);
  opacity: 0.6;
  transition: opacity 0.15s ease, background 0.15s ease;
}

.nav__item:hover {
  opacity: 0.85;
}

.nav__item--active {
  opacity: 1;
  background: rgba(255, 255, 255, 0.14);
}
</style>