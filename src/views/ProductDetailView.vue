<script setup>
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { products } from '../data/products'
import { useCartStore } from '../stores/cart'

// useRoute gives access to URL params — like React's useParams()
const route = useRoute()
const router = useRouter()
const cart = useCartStore()

// Find the product matching the :id param from the URL
const product = computed(() =>
  products.find((p) => p.id === Number(route.params.id))
)

// Redirect to home if product not found
if (!product.value) {
  router.push('/')
}

function handleAddToCart() {
  cart.addItem(product.value)
}
</script>

<template>
  <div v-if="product" class="detail-page">
    <!-- Back Button -->
    <RouterLink to="/" class="back-link">← Back to Products</RouterLink>

    <div class="detail-card">
      <!-- Left: Product Image -->
      <div class="detail-image" :style="{ background: product.gradient }">
        <span class="detail-emoji">{{ product.emoji }}</span>
      </div>

      <!-- Right: Product Info -->
      <div class="detail-info">
        <span class="category-tag">{{ product.category }}</span>
        <h1 class="detail-name">{{ product.name }}</h1>

        <!-- Rating -->
        <div class="rating">
          <span class="stars">{{ '★'.repeat(Math.round(product.rating)) }}{{ '☆'.repeat(5 - Math.round(product.rating)) }}</span>
          <span class="rating-value">{{ product.rating }} out of 5</span>
          <span class="review-count">· {{ product.reviews }} reviews</span>
        </div>

        <!-- Price -->
        <p class="detail-price">${{ product.price.toLocaleString() }}</p>

        <!-- Description -->
        <p class="detail-description">{{ product.description }}</p>

        <!-- Stock -->
        <div class="stock-info" :class="{ 'stock-low': product.stock > 0 && product.stock <= 3, 'stock-out': product.stock === 0 }">
          <span v-if="product.stock === 0">❌ Out of stock</span>
          <span v-else-if="product.stock <= 3">⚠️ Only {{ product.stock }} left in stock!</span>
          <span v-else>✅ In stock ({{ product.stock }} available)</span>
        </div>

        <!-- Add to Cart -->
        <button
          class="add-btn"
          :disabled="product.stock === 0"
          @click="handleAddToCart"
        >
          <span v-if="product.stock === 0">Currently Unavailable</span>
          <span v-else>🛒 Add to Cart</span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.detail-page {
  max-width: 900px;
  margin: 0 auto;
}

.back-link {
  display: inline-block;
  color: var(--primary);
  text-decoration: none;
  font-weight: 600;
  font-size: 14px;
  margin-bottom: 28px;
  transition: gap 0.2s;
}

.back-link:hover {
  text-decoration: underline;
}

.detail-card {
  background: var(--card);
  border-radius: 20px;
  box-shadow: var(--shadow-md);
  overflow: hidden;
  display: grid;
  grid-template-columns: 1fr 1fr;
  min-height: 440px;
}

/* Image Panel */
.detail-image {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 300px;
}

.detail-emoji {
  font-size: 120px;
  filter: drop-shadow(0 8px 16px rgba(0, 0, 0, 0.25));
}

/* Info Panel */
.detail-info {
  padding: 40px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.category-tag {
  display: inline-block;
  padding: 4px 12px;
  background: rgba(66, 184, 131, 0.12);
  color: var(--primary-dark);
  font-size: 12px;
  font-weight: 700;
  border-radius: 50px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  width: fit-content;
}

.detail-name {
  font-size: 26px;
  font-weight: 800;
  color: var(--secondary);
  line-height: 1.2;
}

.rating {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
}

.stars {
  color: #f6ad55;
  font-size: 16px;
  letter-spacing: 2px;
}

.rating-value {
  font-weight: 700;
  font-size: 14px;
}

.review-count {
  color: var(--text-muted);
  font-size: 13px;
}

.detail-price {
  font-size: 36px;
  font-weight: 800;
  color: var(--secondary);
}

.detail-description {
  font-size: 14px;
  color: var(--text-muted);
  line-height: 1.7;
}

/* Stock status */
.stock-info {
  font-size: 14px;
  font-weight: 600;
  padding: 10px 14px;
  border-radius: 8px;
  background: rgba(66, 184, 131, 0.1);
  color: var(--primary-dark);
}

.stock-info.stock-low {
  background: rgba(246, 173, 85, 0.15);
  color: #b7791f;
}

.stock-info.stock-out {
  background: rgba(229, 62, 62, 0.1);
  color: var(--danger);
}

.add-btn {
  padding: 16px 24px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 14px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
  margin-top: auto;
}

.add-btn:hover:not(:disabled) {
  background: var(--primary-dark);
  transform: translateY(-2px);
}

.add-btn:disabled {
  background: #cbd5e0;
  cursor: not-allowed;
}

/* Responsive */
@media (max-width: 640px) {
  .detail-card {
    grid-template-columns: 1fr;
  }

  .detail-image {
    min-height: 220px;
  }

  .detail-info {
    padding: 24px;
  }
}
</style>
