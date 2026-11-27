<script setup>
import { formatRupiah } from "../utils/formatRupiah";

// 1. Buat props untuk menerima item.
const props = defineProps({
  item: { type: Object, required: true },
});
// 2. Buat emits untuk event remove-item.
const emit = defineEmits(["remove-item"]);
// 3. Buat function removeItem().
//    Kirim id produk kepada parent.
function removeItem() {
  emit("remove-item", props.item.id);
}
</script>

<template>
  <div class="bg-slate-800 rounded-xl p-3 mb-3">
    <!-- 4. Tampilkan nama produk. -->
    {{ props.item.name }}
    <!-- 5. Tampilkan quantity. -->
    {{ props.item.quantity }}
    <!-- 6. Tampilkan subtotal (harga x quantity). -->
    {{ formatRupiah(props.item.price * props.item.quantity) }}

    <button
      @click="removeItem()"
      class="bg-red-600 hover:bg-red-500 rounded-lg px-3 py-2 mt-2"
    >
      Hapus
    </button>
  </div>
</template>
