<script setup>
import { formatRupiah } from "../utils/formatRupiah";
import { formatTanggal } from "../utils/formatTanggal";

// 1. [SELESAI] Props untuk menerima satu transaction, bertipe Object.
//    Komponen ini hanya menampilkan data, jadi defineEmits tidak dibutuhkan.
//    Hasil defineProps tidak disimpan ke variabel karena template bisa
//    langsung memakai `transaction`. Simpan ke variabel (const props = ...)
//    hanya kalau script perlu membaca props, misalnya di computed.
defineProps({
  transaction: { type: Object, required: true },
});
</script>

<template>
  <div class="bg-slate-800 rounded-xl p-3 mb-3">
    <!-- 2. [SELESAI] Tanggal transaksi memakai formatTanggal.
         Nilai transaction.date berupa timestamp. -->
    <p class="text-sm text-slate-400 mb-2">
      {{ formatTanggal(transaction.date) }}
    </p>

    <!-- 3. [SELESAI] Daftar item dengan v-for.
         Tiap item menampilkan nama, jumlah, dan subtotal (harga x jumlah).
         Nama di kiri, subtotal di kanan lewat flex justify-between. -->
    <div
      v-for="item in transaction.items"
      :key="item.id"
      class="flex justify-between py-1"
    >
      <span>{{ item.name }} x{{ item.quantity }}</span>
      <span>{{ formatRupiah(item.price * item.quantity) }}</span>
    </div>

    <!-- 4. [SELESAI] Total bungkus lebih dulu, lalu total harga,
         masing-masing berlabel. Total harga memakai formatRupiah.
         Garis pemisah memakai warna slate supaya sejalan dengan tema. -->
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
