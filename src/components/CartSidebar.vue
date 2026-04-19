<script setup>
import { useCartStore } from '../stores/cart'

defineProps({
  isOpen: { type: Boolean, required: true },
})

const emit = defineEmits(['close'])
const cart = useCartStore()
</script>

<template>
  <Transition name="slide">
    <aside v-if="isOpen" class="sidebar">
      <!-- Header -->
      <div class="sidebar-header">
        <h2 class="sidebar-title">🛒 Your Cart <span class="item-count">({{ cart.itemCount }})</span></h2>
        <button class="close-btn" @click="emit('close')" aria-label="Close cart">✕</button>
      </div>

      <!-- Empty State -->
      <div v-if="cart.items.length === 0" class="empty-cart">
        <span class="empty-icon">🛍️</span>
        <p>Your cart is empty</p>
        <button class="continue-btn" @click="emit('close')">Continue Shopping</button>
      </div>

      <!-- Cart Items -->
      <div v-else class="cart-content">
        <ul class="cart-list">
          <li v-for="item in cart.items" :key="item.id" class="cart-item">
            <!-- Mini product image -->
            <div class="item-image" :style="{ background: item.gradient }">
              <span>{{ item.emoji }}</span>
            </div>

            <div class="item-info">
              <p class="item-name">{{ item.name }}</p>
              <p class="item-price">${{ item.price.toLocaleString() }} each</p>

              <!-- Quantity Controls -->
              <div class="qty-controls">
                <button class="qty-btn" @click="cart.updateQuantity(item.id, item.quantity - 1)">−</button>
                <span class="qty-value">{{ item.quantity }}</span>
                <button class="qty-btn" @click="cart.updateQuantity(item.id, item.quantity + 1)">+</button>
              </div>
            </div>

            <div class="item-right">
              <p class="item-total">${{ (item.price * item.quantity).toLocaleString() }}</p>
              <button class="remove-btn" @click="cart.removeItem(item.id)" aria-label="Remove item">🗑️</button>
            </div>
          </li>
        </ul>

        <!-- Summary -->
        <div class="cart-summary">
          <div class="summary-row">
            <span>Subtotal</span>
            <span class="summary-amount">${{ cart.subtotal.toLocaleString() }}</span>
          </div>
          <div class="summary-row">
            <span>Shipping</span>
            <span class="free-shipping">FREE</span>
          </div>
          <div class="summary-row total-row">
            <span>Total</span>
            <span class="total-amount">${{ cart.subtotal.toLocaleString() }}</span>
          </div>

          <button class="checkout-btn">Proceed to Checkout →</button>
          <button class="clear-btn" @click="cart.clearCart()">Clear Cart</button>
        </div>
      </div>
    </aside>
  </Transition>
</template>

<style scoped>
.sidebar {
  position: fixed;
  top: 0;
  right: 0;
  height: 100vh;
  width: 420px;
  max-width: 95vw;
  background: var(--card);
  box-shadow: -4px 0 24px rgba(0, 0, 0, 0.15);
  z-index: 200;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* Header */
.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px;
  border-bottom: 2px solid var(--border);
  background: var(--secondary);
  color: #fff;
}

.sidebar-title {
  font-size: 18px;
  font-weight: 700;
}

.item-count {
  font-size: 14px;
  font-weight: 400;
  opacity: 0.8;
}

.close-btn {
  background: rgba(255, 255, 255, 0.15);
  border: none;
  color: #fff;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  font-size: 14px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.close-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* Empty State */
.empty-cart {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 40px;
  color: var(--text-muted);
}

.empty-icon {
  font-size: 64px;
}

.continue-btn {
  padding: 10px 24px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 50px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.continue-btn:hover {
  background: var(--primary-dark);
}

/* Cart Content */
.cart-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.cart-list {
  flex: 1;
  overflow-y: auto;
  padding: 16px 24px;
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* Cart Item */
.cart-item {
  display: flex;
  gap: 12px;
  align-items: flex-start;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--border);
}

.item-image {
  width: 56px;
  height: 56px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  flex-shrink: 0;
}

.item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.item-name {
  font-size: 14px;
  font-weight: 700;
  color: var(--text);
  line-height: 1.3;
}

.item-price {
  font-size: 12px;
  color: var(--text-muted);
}

.qty-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 4px;
}

.qty-btn {
  width: 26px;
  height: 26px;
  border: 1px solid var(--border);
  background: var(--bg);
  border-radius: 6px;
  font-size: 16px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.15s, border-color 0.15s;
}

.qty-btn:hover {
  background: var(--primary);
  border-color: var(--primary);
  color: #fff;
}

.qty-value {
  font-size: 14px;
  font-weight: 700;
  min-width: 20px;
  text-align: center;
}

.item-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8px;
}

.item-total {
  font-size: 15px;
  font-weight: 800;
  color: var(--secondary);
}

.remove-btn {
  background: none;
  border: none;
  font-size: 16px;
  cursor: pointer;
  opacity: 0.5;
  transition: opacity 0.2s;
  padding: 2px;
}

.remove-btn:hover {
  opacity: 1;
}

/* Summary */
.cart-summary {
  padding: 20px 24px;
  border-top: 2px solid var(--border);
  display: flex;
  flex-direction: column;
  gap: 10px;
  background: #f8fafc;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  font-size: 14px;
  color: var(--text-muted);
}

.summary-amount {
  font-weight: 600;
  color: var(--text);
}

.free-shipping {
  color: var(--primary);
  font-weight: 700;
}

.total-row {
  font-size: 16px;
  font-weight: 700;
  color: var(--text);
  padding-top: 10px;
  border-top: 1px solid var(--border);
}

.total-amount {
  font-size: 20px;
  color: var(--secondary);
}

.checkout-btn {
  width: 100%;
  padding: 14px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 12px;
  font-size: 15px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
  margin-top: 4px;
}

.checkout-btn:hover {
  background: var(--primary-dark);
  transform: translateY(-1px);
}

.clear-btn {
  width: 100%;
  padding: 10px;
  background: none;
  border: 1px solid var(--border);
  border-radius: 12px;
  font-size: 13px;
  color: var(--text-muted);
  cursor: pointer;
  transition: all 0.2s;
}

.clear-btn:hover {
  border-color: var(--danger);
  color: var(--danger);
}
</style>
