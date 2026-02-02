<script setup>
import { ref } from "vue";

// 商品名と数量を一時的に保存する「変数」
const name = ref("");
const quantity = ref(1);

// 親（App.vue）にデータを送るための「連絡係（emit）」を定義
const emit = defineEmits(["add-item"]);

const addItem = () => {
  // 名前が空っぽなら何もしない
  if (name.value.trim() === "") return;

  // 親に「add-item」という名前の合図と一緒に、データを送る（Emit）
  emit("add-item", {
    name: name.value,
    quantity: quantity.value,
  });

  // 入力欄をリセットする
  name.value = "";
  quantity.value = 1;
};
</script>

<template>
  <div class="item-input">
    <input v-model="name" type="text" placeholder="何を買う？" />
    <input v-model.number="quantity" type="number" min="1" />
    <button @click="addItem">追加</button>
  </div>
</template>

<style scoped>
.item-input {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  justify-content: center;
}
input {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}
button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}
</style>
