<script setup>
import { formatRupiah } from "../utils/formatRupiah";
import { formatTanggal } from "../utils/formatTanggal";

// 1. Props: komponen ini menerima satu transaksi dari App.vue.
//    defineEmits tidak dipakai karena komponen ini hanya menampilkan data.
const props = defineProps({
  transaction: { type: Object, required: true },
});
</script>

<template>
  <div class="bg-slate-800 rounded-xl p-3 mb-3">
    <!-- 2. Tanggal -->
    <p class="text-sm text-slate-400 mb-2">
      {{ formatTanggal(transaction.date) }}
    </p>

    <!-- 3. Daftar item: nama + jumlah di kiri, subtotal di kanan -->
    <div
      v-for="item in transaction.items"
      :key="item.id"
      class="flex justify-between py-1"
    >
      <span>{{ item.name }} x{{ item.quantity }}</span>
      <span>{{ formatRupiah(item.price * item.quantity) }}</span>
    </div>

    <!-- 4. Total bungkus, lalu total harga, masing-masing ada labelnya -->
    <div class="border-t border-slate-700 mt-2 pt-2 font-bold">
      <div class="flex justify-between">
        <span>Total bungkus</span>
        <span>{{ transaction.totalQuantity }}</span>
      </div>
      <div class="flex justify-between">
        <span>Total harga</span>
        <span>{{ formatRupiah(transaction.totalPrice) }}</span>
      </div>
    </div>
  </div>
</template>
