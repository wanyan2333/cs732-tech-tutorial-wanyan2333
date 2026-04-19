<script setup>
import { ref, computed } from 'vue'
import { products } from '../data/products'
import ProductCard from '../components/ProductCard.vue'
import SearchFilter from '../components/SearchFilter.vue'

// Reactive state — equivalent to React's useState
const searchQuery = ref('')
const selectedCategory = ref('All')

// computed automatically re-runs when searchQuery or selectedCategory changes
// React equivalent: useMemo(() => ..., [searchQuery, selectedCategory])
const filteredProducts = computed(() => {
  return products.filter((product) => {
    const matchesSearch = product.name.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesCategory =
      selectedCategory.value === 'All' || product.category === selectedCategory.value
    return matchesSearch && matchesCategory
  })
})
</script>

<template>
  <div class="home">
    <div class="hero">
      <h1 class="hero-title">Discover Amazing <span class="highlight">Tech</span></h1>
      <p class="hero-subtitle">Built with Vue 3 · Pinia · Vue Router</p>
    </div>

    <!-- SearchFilter uses v-model for two-way binding -->
    <SearchFilter
      v-model="searchQuery"
      v-model:selected-category="selectedCategory"
    />

    <!-- Results count -->
    <p class="results-info">
      Showing <strong>{{ filteredProducts.length }}</strong> of {{ products.length }} products
      <span v-if="selectedCategory !== 'All'"> in <strong>{{ selectedCategory }}</strong></span>
    </p>

    <!-- Product Grid — v-for renders the list -->
    <div v-if="filteredProducts.length > 0" class="product-grid">
      <ProductCard
        v-for="product in filteredProducts"
        :key="product.id"
        :product="product"
      />
    </div>

    <!-- Empty state when no results match -->
    <div v-else class="no-results">
      <span class="no-results-icon">🔍</span>
      <h3>No products found</h3>
      <p>Try a different search term or category.</p>
      <button
        class="reset-btn"
        @click="searchQuery = ''; selectedCategory = 'All'"
      >
        Reset Filters
      </button>
    </div>
  </div>
</template>

<style scoped>
.home {
  padding-bottom: 60px;
}

/* Hero */
.hero {
  text-align: center;
  margin-bottom: 40px;
}

.hero-title {
  font-size: clamp(28px, 5vw, 48px);
  font-weight: 800;
  color: var(--secondary);
  line-height: 1.2;
  margin-bottom: 8px;
}

.highlight {
  color: var(--primary);
}

.hero-subtitle {
  font-size: 15px;
  color: var(--text-muted);
  letter-spacing: 1px;
}

/* Results info */
.results-info {
  font-size: 14px;
  color: var(--text-muted);
  margin-bottom: 20px;
}

/* Product Grid */
.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 24px;
}

/* No Results */
.no-results {
  text-align: center;
  padding: 80px 20px;
  color: var(--text-muted);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.no-results-icon {
  font-size: 56px;
}

.no-results h3 {
  font-size: 20px;
  color: var(--text);
}

.reset-btn {
  margin-top: 8px;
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

.reset-btn:hover {
  background: var(--primary-dark);
}
</style>
