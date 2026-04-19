<script setup>
import { categories } from '../data/products'

// v-model support: modelValue (search text) + selectedCategory
const props = defineProps({
  modelValue: { type: String, required: true },
  selectedCategory: { type: String, required: true },
})

const emit = defineEmits(['update:modelValue', 'update:selectedCategory'])
</script>

<template>
  <div class="search-filter">
    <!-- Search Input — uses v-model in the parent via modelValue / update:modelValue -->
    <div class="search-box">
      <span class="search-icon">🔍</span>
      <input
        type="text"
        class="search-input"
        placeholder="Search products..."
        :value="modelValue"
        @input="emit('update:modelValue', $event.target.value)"
      />
      <button
        v-if="modelValue"
        class="clear-btn"
        @click="emit('update:modelValue', '')"
        aria-label="Clear search"
      >
        ✕
      </button>
    </div>

    <!-- Category Filter Pills -->
    <div class="categories">
      <button
        v-for="cat in categories"
        :key="cat"
        class="cat-pill"
        :class="{ active: selectedCategory === cat }"
        @click="emit('update:selectedCategory', cat)"
      >
        {{ cat }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.search-filter {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-bottom: 32px;
}

.search-box {
  position: relative;
  max-width: 480px;
}

.search-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 16px;
  pointer-events: none;
}

.search-input {
  width: 100%;
  padding: 12px 40px 12px 42px;
  border: 2px solid var(--border);
  border-radius: 50px;
  font-size: 15px;
  background: var(--card);
  color: var(--text);
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.search-input:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(66, 184, 131, 0.15);
}

.clear-btn {
  position: absolute;
  right: 12px;
  top: 50%;
  transform: translateY(-50%);
  background: var(--border);
  border: none;
  border-radius: 50%;
  width: 22px;
  height: 22px;
  font-size: 11px;
  cursor: pointer;
  color: var(--text-muted);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.clear-btn:hover {
  background: #cbd5e0;
}

.categories {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.cat-pill {
  padding: 6px 16px;
  border: 2px solid var(--border);
  border-radius: 50px;
  background: var(--card);
  color: var(--text-muted);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.cat-pill:hover {
  border-color: var(--primary);
  color: var(--primary);
}

.cat-pill.active {
  background: var(--primary);
  border-color: var(--primary);
  color: #fff;
}
</style>
