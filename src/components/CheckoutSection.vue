<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  content: {
    type: String,
    default: ''
  }
});
</script>

<template>
  <section class="checkout-section">
    <h2>{{ title }}</h2>
    <!-- 渲染傳入的 HTML 內容 -->
    <div v-if="content" class="section-content" v-html="content"></div>
    <div v-else class="section-content"><slot /></div>
  </section>
</template>

<style scoped>
.checkout-section {
  background: #f8f9fa; 
  padding: 15px; 
  border-radius: 8px; 
  margin-bottom: 25px; 
  border: 1px solid #eee;
}

.checkout-section h2 {
  margin-top: 0; 
  font-size: 1.2rem; 
  border-bottom: 2px solid #ddd; 
  padding-bottom: 10px;
  color: #333;
}

/* 確保內部清單與文字樣式正常 */
:deep(ul) { padding-left: 20px; color: #555; line-height: 1.8; }
:deep(p) { margin: 10px 0; font-size: 1.1rem; }
</style>