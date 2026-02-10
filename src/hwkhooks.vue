<template>
  <div>
    <input
      v-model="query"
      placeholder="Search product..."
    />

    <ul ref="listRef">
      <li v-for="item in filteredProducts" :key="item">
        {{ item }}
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, onUpdated } from "vue"

const query = ref("")
const listRef = ref(null)

const products = ref([
  "Laptop",
  "Phone",
  "Tablet",
  "Keyboard",
  "Mouse",
  "Monitor"
])

const filteredProducts = computed(() => {
  return products.value.filter(p =>
    p.toLowerCase().includes(query.value.toLowerCase())
  )
})

onUpdated(() => {
  console.log("Filtered results:", filteredProducts.value)

  if (listRef.value) {
    console.log("Dropdown height:", listRef.value.offsetHeight)
  }
})
</script>
