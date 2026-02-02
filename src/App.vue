<script setup>
import { ref } from "vue";
import ItemInput from "./components/ItemInput.vue";
import ItemList from "./components/ItemList.vue";

const items = ref([{ id: 1, name: "りんご", quantity: 3, completed: false }]);

// 商品追加
const addItem = (newItem) => {
  items.value.push({
    id: Date.now(),
    name: newItem.name,
    quantity: newItem.quantity,
    completed: false,
  });
};

// 完了状態の切り替え
const toggleComplete = (id) => {
  const item = items.value.find((i) => i.id === id);
  if (item) item.completed = !item.completed;
};

// 商品の削除
const deleteItem = (id) => {
  items.value = items.value.filter((i) => i.id !== id);
};
</script>

<template>
  <div class="app-container">
    <h1>🛒 買い物リスト</h1>

    <ItemInput @add-item="addItem" />

    <ItemList
      :items="items"
      @toggle-complete="toggleComplete"
      @delete-item="deleteItem"
    />
  </div>
</template>

<style scoped>
.app-container {
  max-width: 500px;
  margin: 40px auto;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
}
</style>
