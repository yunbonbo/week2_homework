<script setup>
import ItemCard from "./ItemCard.vue";

// 親（App.vue）から商品の配列を受け取る
const props = defineProps({
  items: Array,
});

// さらに親（App.vue）へイベントを中継する
const emit = defineEmits(["toggle-complete", "delete-item"]);
</script>

<template>
  <div class="item-list">
    <p v-if="items.length === 0">リストは空です</p>

    <ItemCard
      v-for="item in items"
      :key="item.id"
      :item="item"
      @toggle-complete="(id) => emit('toggle-complete', id)"
      @delete-item="(id) => emit('delete-item', id)"
    />
  </div>
</template>
