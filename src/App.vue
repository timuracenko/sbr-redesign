<script setup>
import { ref, computed } from 'vue'
import SpaceView from './components/SpaceView.vue'
import PeopleView from './components/PeopleView.vue'
import ProfileView from './components/ProfileView.vue'
import AppNav from './components/AppNav.vue'
import BookingModal from './components/BookingModal.vue'
import NewEventModal from './components/NewEventModal.vue'
import ErrorModal from './components/ErrorModal.vue'

const tab = ref('space')
const modal = ref(null)

const navItems = [
  { id: 'equipment', label: 'Аппаратура' },
  { id: 'people', label: 'Люди' },
  { id: 'space', label: 'Пространство' },
  { id: 'profile', label: 'Профиль' },
]

const activeLabel = computed(() => navItems.find(n => n.id === tab.value)?.label || '')
</script>

<template>
  <div class="app">
    <main class="app__main">
      <SpaceView v-if="tab === 'space'" @booking="modal = 'booking'" @newevent="modal = 'new'" />
      <PeopleView v-else-if="tab === 'people'" @newevent="modal = 'new'" />
      <ProfileView v-else-if="tab === 'profile'" />
      <div v-else class="empty">
        <h2>Аппаратура</h2>
        <p>Раздел в разработке</p>
      </div>
    </main>

    <AppNav :items="navItems" :active="tab" @change="tab = $event" />

    <BookingModal v-if="modal === 'booking'" @close="modal = null" @error="modal = 'error'" />
    <NewEventModal v-if="modal === 'new'" @close="modal = null" @error="modal = 'error'" />
    <ErrorModal v-if="modal === 'error'" @close="modal = null" />
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg);
}

.app__main {
  flex: 1;
  padding-bottom: 24px;
}

.empty {
  padding: 60px 0;
  text-align: center;
}

.empty h2 {
  font-size: 24px;
  margin-bottom: 8px;
}

.empty p {
  color: var(--muted);
}
</style>