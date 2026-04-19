<script setup>
import { ref } from 'vue'
import NavBar from './components/NavBar.vue'
import CartSidebar from './components/CartSidebar.vue'

const isCartOpen = ref(false)
</script>

<template>
  <NavBar @open-cart="isCartOpen = true" />

  <main class="main-content">
    <RouterView />
  </main>

  <!-- Cart Sidebar (slides in from right) -->
  <CartSidebar :is-open="isCartOpen" @close="isCartOpen = false" />

  <!-- Dark overlay behind cart -->
  <Transition name="overlay">
    <div v-if="isCartOpen" class="overlay" @click="isCartOpen = false" />
  </Transition>
</template>

<style scoped>
.main-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 24px;
  min-height: calc(100vh - var(--navbar-height));
}
</style>
