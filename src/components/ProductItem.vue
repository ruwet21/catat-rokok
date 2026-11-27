<script setup>
import { formatRupiah } from "../utils/formatRupiah";

// 1. Buat props untuk menerima satu product.
const props = defineProps({
  product: { type: Object, required: true },
});
// 2. Buat emits untuk event add-to-cart.
const emit = defineEmits(["add-to-cart"]);
// 3. Buat function addProduct().
//    Function mengirimkan data product kepada parent.
function addProduct() {
  emit("add-to-cart", props.product);
}
</script>

<template>
  <article class="bg-slate-900 border border-slate-700 rounded-xl p-3">
    <div class="bg-blue-50 text-blue-700 rounded-lg p-5 text-center mb-3">
      <span class="text-3xl">📦</span>
    </div>

    <!-- 4. Tampilkan nama produk. -->
    {{ props.product.name }}
    <!-- 5. Tampilkan harga produk dengan formatRupiah. -->
    {{ formatRupiah(product.price) }}

    <button
      @click="addProduct"
      class="bg-green-600 hover:bg-green-500 w-full rounded-lg p-2 mt-3"
    >
      + Tambah Bungkus
    </button>
  </article>
</template>
