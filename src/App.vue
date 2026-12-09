<script setup>
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import BookingForm from './components/BookingForm.vue'
import BookingTable from './components/BookingTable.vue'
import Features from './components/Features.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="page">
    <Header />
    <main>
      <Hero />
      <section class="section">
        <div class="container section__split">
          <BookingForm />
          <BookingTable />
        </div>
      </section>
      <Features />
    </main>
    <Footer />
  </div>
</template>

<style scoped>
.section {
  padding: 48px 0;
}

.section__split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px;
  align-items: start;
}

@media (max-width: 860px) {
  .section__split {
    grid-template-columns: 1fr;
  }
}
</style>