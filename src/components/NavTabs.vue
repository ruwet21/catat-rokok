<script setup>
// 1. Buat props untuk menerima activeTab.
const props = defineProps({
  activeTab: { type: String, required: true },
});

// 2. Buat emits untuk event change-tab.
const emit = defineEmits(["change-tab"]);
// 3. Buat function selectTab(tab).
//    Function menerima nama tab dan mengirimkannya ke parent menggunakan emit.
function selectTab(tab) {
  emit("change-tab", tab);
}

const tabs = [
  { id: "home", label: "Beranda" },
  { id: "cart", label: "Keranjang" },
  { id: "history", label: "Riwayat" },
];
</script>

<template>
  <nav class="flex gap-2 bg-slate-800 p-2 rounded-xl mb-5">
    <button
      v-for="tab in tabs"
      :key="tab.id"
      @click="selectTab(tab.id)"
      class="flex-1 rounded-lg p-2 text-sm"
      :class="activeTab === tab.id ? 'bg-blue-600' : 'bg-slate-700'"
    >
      {{ tab.label }}
    </button>
  </nav>
</template>
