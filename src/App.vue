<script setup>
import { ref, computed, onMounted } from "vue";

import AppHeader from "./components/AppHeader.vue";
import NavTabs from "./components/NavTabs.vue";
import ProductList from "./components/ProductList.vue";
import CartItem from "./components/CartItem.vue";
import HistoryItem from "./components/HistoryItem.vue";

import { db } from "./firebase.js";

import {
  collection,
  addDoc,
  getDocs,
  query,
  orderBy,
  // TODO 30: import 2 fungsi Firestore:
  // satu untuk menunjuk SATU dokumen, satu untuk menghapusnya
  doc,
  deleteDoc,
} from "firebase/firestore";

// ===== BAGIAN LATIHAN 01 =====
const cart = ref([]);
const activeTab = ref("home");
const history = ref([]);
const isSaving = ref(false);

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

// ===== LATIHAN 04: FIREBASE FIRESTORE =====
const historyRef = collection(db, "catat_rokok");

async function loadHistory() {
  try {
    const q = query(historyRef, orderBy("date", "desc"));

    const querySnapshot = await getDocs(q);

    history.value = querySnapshot.docs.map((item) => ({
      ...item.data(),
      docId: item.id,
    }));
  } catch (error) {
    console.error("Error loading history:", error);
  }
}

onMounted(() => {
  loadHistory();
});

async function persistHistory(transaction) {
  try {
    // TODO 31a: addDoc mengembalikan sesuatu.
    // Kembalikan hasilnya ke pemanggil.
    return await addDoc(historyRef, {
      ...transaction,
    });
  } catch (error) {
    console.error("Error saving transaction:", error);
    throw error;
  }
}

async function saveTransaction() {
  if (isSaving.value) {
    return;
  }

  if (cart.value.length === 0) {
    return;
  }

  isSaving.value = true;

  const transaction = {
    id: Date.now(),
    date: Date.now(),
    items: cart.value.map((item) => ({ ...item })),
    totalQuantity: totalQuantity.value,
    totalPrice: totalPrice.value,
  };

  try {
    // TODO 31b: tangkap hasil persistHistory, lalu simpan
    // id dokumennya ke transaction.docId SEBELUM masuk history
    const ruwetRef = await persistHistory(transaction);
    transaction.docId = ruwetRef.id;

    history.value.unshift(transaction);

    cart.value = [];

    changeTab("history");
  } catch (error) {
    console.error("Error adding transaction:", error);
    alert("Gagal menyimpan transaksi. Silakan coba lagi.");
  } finally {
    isSaving.value = false;
  }
}

// ===== LATIHAN 05: HAPUS RIWAYAT =====

// TODO 34: buat async function removeHistory(docId)
// a. konfirmasi dulu ke user, kalau batal langsung keluar
// b. try: hapus dokumen di Firestore (tunggu sampai selesai)
// c. buang transaksi itu dari history.value
//    (polanya mirip removeFromCart)
// d. catch: console.error + alert
async function removeHistory(docId) {
  const yakin = window.confirm("Yakin mau hapus riwayat ini?");
  if (!yakin) return;

  try {
    await deleteDoc(doc(db, "catat_rokok", docId));
    history.value = history.value.filter((item) => item.docId !== docId);
  } catch (error) {
    console.error("Error delete transaction:", error);
    alert("Gagal hapus transaksi. Silakan coba lagi.");
  }
}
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

        <button
          v-if="cart.length !== 0"
          :disabled="isSaving"
          @click="saveTransaction"
          class="bg-green-600 hover:bg-green-500 disabled:opacity-50 disabled:cursor-not-allowed w-full rounded-lg p-2 mt-3"
        >
          {{ isSaving ? "Menyimpan..." : "Simpan Pembelian" }}
        </button>
      </div>

      <div v-else>
        <h2 class="text-xl font-bold mb-4">Riwayat</h2>

        <!-- TODO 35: dengarkan event dari HistoryItem,
             sambungkan ke removeHistory -->
        <HistoryItem
          v-for="transaction in history"
          :key="transaction.id"
          :transaction
          @delete-history="removeHistory"
        />

        <p v-if="history.length === 0" class="text-slate-400">
          Belum ada riwayat transaksi.
        </p>
      </div>
    </main>
  </div>
</template>
