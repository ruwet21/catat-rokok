<script setup>
import ProductItem from "../components/ProductItem.vue";

// 1. Buat props untuk menerima products.
const props = defineProps({
  products: { type: Array, required: true },
});
// 2. Buat emits untuk event add-to-cart.
const emit = defineEmits(["add-to-cart"]);
// 3. Buat function handleAdd(product).
//    Function menerima produk dari ProductItem.
//    Kemudian teruskan produk tersebut ke App.vue.
function handleAdd(product) {
  emit("add-to-cart", product);
}
</script>

<template>
  <section>
    <h2 class="text-lg font-bold mb-4">Pilih Rokok</h2>

    <div class="grid grid-cols-2 gap-3">
      <!-- 4. Gunakan v-for untuk menampilkan ProductItem.
           Setiap komponen menerima satu produk melalui props.
           Dengarkan event add-to-cart dari child. -->
      <ProductItem
        v-for="product in products"
        :key="product.id"
        :product="product"
        @add-to-cart="handleAdd"
      />
    </div>
  </section>
</template>
