<script setup>
import { useCartStore } from '../stores/cart'

const props = defineProps({
  product: { type: Object, required: true },
})

const cart = useCartStore()

function handleAddToCart() {
  cart.addItem(props.product)
}
</script>

<template>
  <div class="card" :class="{ 'out-of-stock': product.stock === 0 }">
    <!-- Product Image Area (gradient + emoji) -->
    <RouterLink :to="`/product/${product.id}`" class="card-image-link">
      <div class="card-image" :style="{ background: product.gradient }">
        <span class="product-emoji">{{ product.emoji }}</span>
        <span v-if="product.stock === 0" class="sold-out-badge">Sold Out</span>
        <span v-else-if="product.stock <= 3" class="low-stock-badge">Only {{ product.stock }} left!</span>
      </div>
    </RouterLink>

    <!-- Product Info -->
    <div class="card-body">
      <span class="category-tag">{{ product.category }}</span>
      <RouterLink :to="`/product/${product.id}`" class="product-name-link">
        <h3 class="product-name">{{ product.name }}</h3>
      </RouterLink>

      <!-- Star Rating -->
      <div class="rating">
        <span class="stars">{{ '★'.repeat(Math.round(product.rating)) }}{{ '☆'.repeat(5 - Math.round(product.rating)) }}</span>
        <span class="rating-value">{{ product.rating }}</span>
        <span class="review-count">({{ product.reviews }})</span>
      </div>

      <div class="card-footer">
        <span class="price">${{ product.price.toLocaleString() }}</span>
        <button
          class="add-btn"
          :disabled="product.stock === 0"
          @click="handleAddToCart"
        >
          <span v-if="product.stock === 0">Sold Out</span>
          <span v-else>Add to Cart</span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: var(--card);
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  display: flex;
  flex-direction: column;
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow-lg);
}

.card.out-of-stock {
  opacity: 0.75;
}

/* Image Area */
.card-image-link {
  display: block;
  text-decoration: none;
}

.card-image {
  position: relative;
  height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.product-emoji {
  font-size: 72px;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
  transition: transform 0.3s ease;
}

.card:hover .product-emoji {
  transform: scale(1.1);
}

.sold-out-badge,
.low-stock-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 4px 10px;
  border-radius: 50px;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.sold-out-badge {
  background: rgba(0, 0, 0, 0.5);
  color: #fff;
}

.low-stock-badge {
  background: rgba(255, 200, 0, 0.9);
  color: #7a4f00;
}

/* Body */
.card-body {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.category-tag {
  display: inline-block;
  padding: 3px 10px;
  background: rgba(66, 184, 131, 0.12);
  color: var(--primary-dark);
  font-size: 11px;
  font-weight: 700;
  border-radius: 50px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  width: fit-content;
}

.product-name-link {
  text-decoration: none;
}

.product-name {
  font-size: 15px;
  font-weight: 700;
  color: var(--text);
  line-height: 1.3;
}

.product-name-link:hover .product-name {
  color: var(--primary);
}

/* Rating */
.rating {
  display: flex;
  align-items: center;
  gap: 4px;
}

.stars {
  color: #f6ad55;
  font-size: 13px;
  letter-spacing: 1px;
}

.rating-value {
  font-size: 13px;
  font-weight: 700;
  color: var(--text);
}

.review-count {
  font-size: 12px;
  color: var(--text-muted);
}

/* Footer */
.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: auto;
  padding-top: 8px;
  border-top: 1px solid var(--border);
}

.price {
  font-size: 20px;
  font-weight: 800;
  color: var(--secondary);
}

.add-btn {
  padding: 8px 16px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 50px;
  font-size: 13px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.1s ease;
}

.add-btn:hover:not(:disabled) {
  background: var(--primary-dark);
  transform: translateY(-1px);
}

.add-btn:active:not(:disabled) {
  transform: translateY(0);
}

.add-btn:disabled {
  background: #cbd5e0;
  cursor: not-allowed;
}
</style>
