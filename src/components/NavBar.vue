<script setup>
import { ref, watch } from 'vue'
import { useCartStore } from '../stores/cart'

const emit = defineEmits(['open-cart'])
const cart = useCartStore()

// Trigger badge pulse animation whenever itemCount changes
const badgePulse = ref(false)
watch(
  () => cart.itemCount,
  () => {
    badgePulse.value = true
    setTimeout(() => (badgePulse.value = false), 300)
  }
)
</script>

<template>
  <header class="navbar">
    <div class="navbar-inner">
      <RouterLink to="/" class="brand">
        <span class="brand-logo">🛍️</span>
        <span class="brand-name">VueShop</span>
      </RouterLink>

      <button class="cart-btn" @click="emit('open-cart')" aria-label="Open cart">
        <span class="cart-icon">🛒</span>
        <Transition name="badge-pop">
          <span
            v-if="cart.itemCount > 0"
            class="cart-badge"
            :class="{ 'badge-pulse': badgePulse }"
          >
            {{ cart.itemCount }}
          </span>
        </Transition>
        <span class="cart-label">Cart</span>
      </button>
    </div>
  </header>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 50;
  background: var(--secondary);
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.2);
  height: var(--navbar-height);
}

.navbar-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
  color: #fff;
}

.brand-logo {
  font-size: 28px;
}

.brand-name {
  font-size: 22px;
  font-weight: 700;
  letter-spacing: -0.5px;
  color: var(--primary);
}

.cart-btn {
  position: relative;
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 50px;
  padding: 8px 20px;
  cursor: pointer;
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  transition: background 0.2s ease, transform 0.1s ease;
}

.cart-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-1px);
}

.cart-btn:active {
  transform: translateY(0);
}

.cart-icon {
  font-size: 20px;
}

.cart-label {
  color: #fff;
}

.cart-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: var(--primary);
  color: #fff;
  font-size: 11px;
  font-weight: 700;
  min-width: 20px;
  height: 20px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 5px;
  box-shadow: 0 2px 6px rgba(66, 184, 131, 0.5);
}

.badge-pop-enter-active {
  animation: badge-pop 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.badge-pop-leave-active {
  animation: badge-pop 0.2s ease reverse;
}

@keyframes badge-pop {
  from { transform: scale(0); opacity: 0; }
  to   { transform: scale(1); opacity: 1; }
}
</style>
