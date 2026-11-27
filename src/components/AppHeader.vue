<script setup>
import { formatRupiah } from "../utils/formatRupiah";

// 1. Buat props untuk menerima totalPrice dan totalQuantity.
// 2. Tentukan tipe data masing-masing props.
const props = defineProps({
  totalPrice: {
    type: Number,
    required: true,
  },
  totalQuantity: {
    type: Number,
    required: true,
  },
});
</script>

<template>
  <header class="bg-blue-800 rounded-xl p-4 mb-4">
    <h1 class="text-xl font-bold">CATAT ROKOK</h1>

    <div class="grid grid-cols-2 gap-3 mt-4">
      <div class="bg-blue-700 rounded-lg p-3">
        <p class="text-sm text-blue-100">Total Pembelian</p>
        <!-- 3. Tampilkan totalPrice dengan formatRupiah. -->
        <p class="text-xl font-bold">{{ formatRupiah(totalPrice) }}</p>
      </div>

      <div class="bg-blue-700 rounded-lg p-3">
        <p class="text-sm text-blue-100">Jumlah Bungkus</p>
        <!-- 4. Tampilkan totalQuantity. -->
        {{ props.totalQuantity }}
      </div>
    </div>
  </header>
</template>
