<script setup>
import { ref, computed } from "vue";

import AppHeader from "./components/AppHeader.vue";
import NavTabs from "./components/NavTabs.vue";
import ProductList from "./components/ProductList.vue";
import CartItem from "./components/CartItem.vue";
import HistoryItem from "./components/HistoryItem.vue";

// ===== BAGIAN LATIHAN 01 (sudah selesai, jangan diubah) =====
const cart = ref([]);
const activeTab = ref("home");
const totalQuantity = computed(() => {
  return cart.value.reduce((total, item) => {
    return total + item.quantity;
  }, 0);
});
const totalPrice = computed(() => {
  return cart.value.reduce((acc, curr) => {
    return acc + curr.price * curr.quantity;
  }, 0);
});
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
function removeFromCart(id) {
  cart.value = cart.value.filter((item) => item.id !== id);
}
function changeTab(tab) {
  activeTab.value = tab;
}

const products = ref([
  { id: 1, name: "Gudang Garam", price: 25000 },
  { id: 2, name: "Surya", price: 24000 },
  { id: 3, name: "Sampoerna", price: 28000 },
  { id: 4, name: "Djarum Super", price: 26000 },
]);

// ===== LATIHAN 02: SIMPAN PEMBELIAN KE RIWAYAT =====
// Status: langkah 12 sampai 17 sudah dikerjakan.
//
// Bentuk satu transaksi yang disimpan di riwayat:
// {
//   id: 1733300000000,          // angka unik
//   date: 1733300000000,        // angka waktu (timestamp)
//   items: [ { id, name, price, quantity }, ... ],
//   totalQuantity: 3,
//   totalPrice: 75000,
// }

// 12. [SELESAI] State history berupa array kosong.
//     Diletakkan di App.vue, bukan di HistoryItem, karena App.vue yang
//     mengubah history (lewat saveTransaction), sama seperti cart dan
//     activeTab. HistoryItem hanya menerima satu transaksi lewat props.
const history = ref([]);

// 13. [SELESAI] saveTransaction():
//     a. Jika keranjang kosong, function berhenti (return).
//     b. Objek transaksi disusun sesuai bentuk di atas.
//        - id dan date memakai Date.now().
//        - items: salinan setiap objek item keranjang (map + spread objek).
//          Dibuat salinan karena addToCart mengubah quantity di tempat;
//          kalau objeknya sama, riwayat ikut berubah.
//        - totalQuantity dan totalPrice dibaca lewat .value.
//     c. Transaksi dimasukkan ke history dengan unshift (terbaru di atas).
//     d. Keranjang dikosongkan.
//     Urutan c sebelum d wajib: totalPrice dan totalQuantity dihitung dari
//     cart, jadi harus dibaca sebelum keranjang dikosongkan.
//     Cara menguji: simpan, tambah bungkus lagi, lalu lihat tab Riwayat.
function saveTransaction() {
  if (cart.value.length === 0) {
    return;
  }

  history.value.unshift({
    id: Date.now(),
    date: Date.now(),
    items: cart.value.map((item) => ({ ...item })),
    totalQuantity: totalQuantity.value,
    totalPrice: totalPrice.value,
  });

  cart.value = [];
  // 14. [SELESAI] Pindah ke tab Riwayat memakai changeTab, diletakkan di
  //     baris terakhir setelah transaksi tersimpan dan keranjang kosong.
  changeTab("history");
}

// BONUS (kerjakan hanya setelah 12 sampai 17 berjalan dan lolos semua uji di README)
// B1. Simpan riwayat ke localStorage supaya tidak hilang saat halaman di-refresh.
//     - localStorage hanya menyimpan string. Cari tahu cara mengubah array
//       berisi objek menjadi string dan sebaliknya.
//     - Pikirkan kapan data dibaca (saat halaman dibuka) dan kapan ditulis.
//     - Pikirkan nilai awal untuk pengguna baru yang localStorage-nya masih kosong.
</script>

<template>
  <div class="min-h-screen bg-slate-950 text-white p-4">
    <main class="mx-auto max-w-xl">
      <AppHeader :totalPrice :totalQuantity />

      <NavTabs :activeTab @change-tab="changeTab" />

      <div v-if="activeTab === 'home'">
        <ProductList :products @add-to-cart="addToCart" />
      </div>

      <div v-else-if="activeTab === 'cart'">
        <h2 class="text-xl font-bold mb-4">Keranjang</h2>

        <CartItem
          v-for="item in cart"
          :key="item.id"
          :item
          @remove-item="removeFromCart"
        />

        <p v-if="cart.length === 0" class="text-slate-400">
          Keranjang masih kosong.
        </p>

        <!-- 15. [SELESAI] Tombol "Simpan Pembelian".
             - Muncul hanya jika keranjang tidak kosong (v-if).
             - Saat diklik menjalankan saveTransaction.
             - Class tombol meniru tombol hijau di ProductItem.vue. -->
        <button
          v-if="cart.length !== 0"
          @click="saveTransaction"
          class="bg-green-600 hover:bg-green-500 w-full rounded-lg p-2 mt-3"
        >
          Simpan Pembelian
        </button>
      </div>

      <div v-else>
        <h2 class="text-xl font-bold mb-4">Riwayat</h2>

        <!-- 16. [SELESAI] HistoryItem ditampilkan dengan v-for dari history.
             - Setiap transaksi dikirim lewat props.
             - :key memakai transaction.id karena unik per transaksi.
             - Gaya kartu (p-3, mb-3, bg-slate-800) diatur di HistoryItem.vue,
               jadi tidak ada class tambahan di sini supaya tidak bentrok. -->
        <HistoryItem
          v-for="transaction in history"
          :key="transaction.id"
          :transaction
        />

        <!-- 17. [SELESAI] Teks ini hanya tampil saat history masih kosong. -->
        <p v-if="history.length === 0" class="text-slate-400">
          Belum ada riwayat transaksi.
        </p>
      </div>
    </main>
  </div>
</template>
