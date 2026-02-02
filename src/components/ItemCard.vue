<script setup>
// 親から「item」というデータを受け取る設定（Props）
const props = defineProps({
  item: Object,
});

// 親へ「完了切り替え」と「削除」を知らせる設定（Emit）
const emit = defineEmits(["toggle-complete", "delete-item"]);
</script>

<template>
  <div class="item-card" :class="{ completed: item.completed }">
    <input
      type="checkbox"
      :checked="item.completed"
      @change="emit('toggle-complete', item.id)"
    />

    <span class="item-info">{{ item.name }} ({{ item.quantity }}個)</span>

    <button @click="emit('delete-item', item.id)" class="delete-btn">
      削除
    </button>
  </div>
</template>

<style scoped>
.item-card {
  display: flex;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
  gap: 10px;
}
.completed .item-info {
  text-decoration: line-through; /* 完了したら取り消し線を引く */
  color: #888;
}
.delete-btn {
  margin-left: auto;
  background-color: #ff4d4d;
  color: white;
  border: none;
  border-radius: 4px;
  padding: 4px 8px;
  cursor: pointer;
}
</style>
