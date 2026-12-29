<script setup>
defineProps({
  id: Number,
  name: String,
  price: Number,
  desc: String,
  emoji: { type: String, default: '🍽️' },
  category: { type: String, default: '' },
  available: { type: Boolean, default: true }
});

const emit = defineEmits(['open']);
</script>

<template>
  <div class="product-card">
    <div class="thumb" aria-hidden="true">{{ emoji }}</div>
    <div class="product-info">
      <h2>{{ name }} <span v-if="category" class="tag">{{ category }}</span></h2>
      <p>${{ price }}</p>
      <div class="desc-preview">{{ desc }}</div>
    </div>
    <button :disabled="!available" @click="emit('open', id)">{{ available ? '選購' : '已售完' }}</button>
  </div>
</template>

<style scoped>
.product-card {
  border: 1px solid #eee; padding: 15px; border-radius: 8px; margin-bottom: 15px;
  display: flex; justify-content: space-between; align-items: center; background-color: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}
.thumb {
  flex: 0 0 64px; height: 64px; margin-right: 12px; border-radius: 10px;
  display: flex; align-items: center; justify-content: center; font-size: 2rem;
  background: linear-gradient(135deg, #fff3e0, #ffe0b2);
}
.product-info { flex: 1; padding-right: 10px; }
.product-info h2 { margin: 0 0 5px 0; font-size: 1.1rem; }
.product-info p { margin: 0; color: #e74c3c; font-weight: bold; }
.product-info .desc-preview { color: #888; font-size: 0.85rem; margin-top: 4px; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
button { background-color: #3498db; color: white; border: none; padding: 8px 12px; border-radius: 5px; cursor: pointer; white-space: nowrap; }
button:hover { background-color: #2980b9; }
button:disabled { background-color: #bbb; cursor: not-allowed; }
@media (max-width: 480px) {
  .product-card { padding: 12px; }
  .thumb { flex-basis: 52px; height: 52px; font-size: 1.6rem; margin-right: 10px; }
  .product-info h2 { font-size: 1rem; }
  button { padding: 12px 14px; }
}
.tag { font-size: 0.7rem; background: #fff3e0; color: #e67e22; padding: 2px 7px; border-radius: 999px; vertical-align: middle; }
</style>
