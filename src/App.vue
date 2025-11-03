<template>
  <div :class="['page', pageClass]">
    <header class="topbar">
      <h1>E-Commerce Catalog</h1>
      <button @click="nextProduct" class="btn">Next Product</button>
    </header>

    <main class="container">
      <div v-if="loading" class="center">Loading...</div>

      <section v-else>
        <article v-if="product" class="card">
          <img :src="product.image" alt="product image" class="product-img" />
          <div class="card-body">
            <h2 class="title">{{ product.title }}</h2>
            <p class="price">Rp {{ formatPrice(product.price) }}</p>
            <p class="desc">{{ product.description }}</p>
            <p class="cat">Category: {{ product.category }}</p>
          </div>
        </article>

        <div v-else class="unavailable">
          <h2>Product Unavailable</h2>
          <p>Produk bukan kategori men's clothing atau women's clothing. Tekan Next Product untuk mencoba produk lain.</p>
        </div>
      </section>
    </main>

    <footer class="footer">
      <small>Data from FakeStoreAPI</small>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const index = ref(1)
const product = ref(null)
const loading = ref(false)
const pageClass = ref('page-unavailable')

const fetchProduct = async () => {
  loading.value = true
  try {
    const res = await fetch(`https://fakestoreapi.com/products/${index.value}`)
    if (!res.ok) throw new Error('Fetch error')
    const data = await res.json()
    const cat = (data.category || '').toLowerCase()
    if (cat === "men's clothing") {
      product.value = data
      pageClass.value = 'page-men'
    } else if (cat === "women's clothing") {
      product.value = data
      pageClass.value = 'page-women'
    } else {
      product.value = null
      pageClass.value = 'page-unavailable'
    }
  } catch (e) {
    product.value = null
    pageClass.value = 'page-unavailable'
    console.error(e)
  } finally {
    loading.value = false
  }
}

const nextProduct = () => {
  index.value++
  if (index.value > 20) index.value = 1
  fetchProduct()
}

const formatPrice = (p) => {
  return Number(p).toLocaleString('id-ID', { minimumFractionDigits: 0, maximumFractionDigits: 0 })
}

onMounted(() => {
  fetchProduct()
})
</script>
