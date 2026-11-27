<script setup>
import { ref, computed } from "vue";

import AppHeader from "./components/AppHeader.vue";
import NavTabs from "./components/NavTabs.vue";
import ProductList from "./components/ProductList.vue";
import CartItem from "./components/CartItem.vue";

// 1. Buat state cart berupa array kosong.
const cart = ref([]);
// 2. Buat state activeTab dengan nilai awal 'home'.
const activeTab = ref("home");
// 3. Buat computed untuk menghitung total seluruh bungkus.
const totalQuantity = computed(() => {
  return cart.value.reduce((total, item) => {
    return total + item.quantity;
  }, 0);
});
// 4. Buat computed untuk menghitung total harga belanja.
const totalPrice = computed(() => {
  return cart.value.reduce((acc, curr) => {
    return acc + curr.price * curr.quantity;
  }, 0);
});
// 5. Buat function addToCart(product).
// Cari apakah produk sudah ada di cart.
// Jika sudah ada, tambahkan quantity.
// Jika belum ada, masukkan produk baru dengan quantity 1.
function addToCart(product) {
  const existingProduct = cart.value.find((item) => item.id === product.id);
  if (existingProduct) {
    existingProduct.quantity += 1;
  } else {
    cart.value.push({
      id: product.id,
      name: product.name,
      price: product.price,
      quantity: 1,
    });
  }
}
// 6. Buat function removeFromCart(id).
// Hapus produk berdasarkan id.
function removeFromCart(id) {
  cart.value = cart.value.filter((item) => item.id !== id);
}
// 7. Buat function changeTab(tab).
// Ubah nilai activeTab.
function changeTab(tab) {
  activeTab.value = tab;
}

const products = ref([
  { id: 1, name: "Gudang Garam", price: 25000 },
  { id: 2, name: "Surya", price: 24000 },
  { id: 3, name: "Sampoerna", price: 28000 },
  { id: 4, name: "Djarum Super", price: 26000 },
]);
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-white p-4">
    <main class="mx-auto max-w-xl">
      <!-- 8. Kirim total belanja dan jumlah bungkus ke AppHeader melalui props. -->
      <AppHeader :totalPrice :totalQuantity />

      <!-- 9. Kirim activeTab ke NavTabs. Dengarkan event perubahan tab. -->
      <NavTabs :activeTab @change-tab="changeTab" />

      <div v-if="activeTab === 'home'">
        <!-- 10. Kirim products ke ProductList. Dengarkan event add-to-cart. -->
        <ProductList :products @add-to-cart="addToCart" />
      </div>

      <div v-else-if="activeTab === 'cart'">
        <h2 class="text-xl font-bold mb-4">Keranjang</h2>

        <!-- 11. Tampilkan CartItem menggunakan v-for.
             Kirim setiap item melalui props.
             Dengarkan event remove-item. -->
        <CartItem
          v-for="item in cart"
          :key="item.id"
          :item
          @remove-item="removeFromCart"
        />

        <p v-if="cart.length === 0" class="text-slate-400">
          Keranjang masih kosong.
        </p>
      </div>

      <div v-else>
        <h2 class="text-xl font-bold">Riwayat</h2>
        <p class="text-slate-400 mt-2">Belum ada riwayat transaksi.</p>
      </div>
    </main>
  </div>
</template>
