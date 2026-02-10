<script setup>
import { ref, computed, onUpdated } from 'vue'

const searchQuery = ref('')
const dropdownRef = ref(null)

const products = ref([
  'Laptop',
  'Smartphone',
  'Headphones',
  'Keyboard',
  'Mouse',
  'Monitor',
  'Tablet',
  'Charger'
])

// Live filtering
const filteredProducts = computed(() =>
  products.value.filter(product =>
    product.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
)

// Post-render action
onUpdated(() => {
  console.log('Filtered results:', filteredProducts.value)

  if (dropdownRef.value) {
    console.log(
      'Dropdown height:',
      dropdownRef.value.offsetHeight + 'px'
    )
  }
})
</script>

<template>
  <div class="search-container">
    <input
      type="text"
      v-model="searchQuery"
      placeholder="Search products..."
      class="search-input"
    />

    <ul
      v-if="searchQuery && filteredProducts.length"
      ref="dropdownRef"
      class="dropdown"
    >
      <li v-for="product in filteredProducts" :key="product">
        {{ product }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
.search-container {
  width: 300px;
  margin: 50px auto;
  position: relative;
}

.search-input {
  width: 100%;
  padding: 10px;
}

.dropdown {
  list-style: none;
  margin: 0;
  padding: 0;
  border: 1px solid #ccc;
  position: absolute;
  width: 100%;
  background: white;
}

.dropdown li {
  padding: 8px;
  cursor: pointer;
}

.dropdown li:hover {
  background: #f0f0f0;
}
</style>
