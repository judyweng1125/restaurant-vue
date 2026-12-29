<script setup>
import { ref, computed } from 'vue';
// 1. 引入兩個我們拆分好的元件
import ProductCard from './components/ProductCard.vue';
import CheckoutSection from './components/CheckoutSection.vue';

// 目前在哪個頁面：'menu' 菜單、'checkout' 結帳、'success' 訂單成立
const currentPage = ref('home');

// 2. 菜單資料：後台修改會存進 localStorage，前端讀同一份資料
const defaultMenu = [
  { id: 1, name: '經典滷肉飯', price: 50, emoji: '🍚', category: '主餐', available: true, desc: '肥瘦相間的嚴選豬肉，慢火熬煮淋上獨門醬汁，在地人最愛的經典美味。' },
  { id: 2, name: '香酥排骨飯', price: 95, emoji: '🍱', category: '主餐', available: true, desc: '現炸大塊排骨，外皮金黃酥脆內層多汁，搭配三樣每日現炒配菜。' },
  { id: 3, name: '招牌雞腿飯', price: 115, emoji: '🍗', category: '主餐', available: true, desc: '滷到入味的大雞腿，配上滷蛋與季節時蔬，份量十足。' },
  { id: 4, name: '番茄蛋炒飯', price: 80, emoji: '🍅', category: '主餐', available: true, desc: '酸甜番茄與蛋香拌炒，粒粒分明的家常炒飯。' },
  { id: 5, name: '黃金炸豆腐', price: 45, emoji: '🧈', category: '小菜', available: true, desc: '外皮金黃酥脆，內層軟嫩如布丁，附特製蒜蓉醬油膏。' },
  { id: 6, name: '涼拌小黃瓜', price: 40, emoji: '🥒', category: '小菜', available: true, desc: '蒜香微辣，清爽解膩的小菜。' },
  { id: 7, name: '玉米濃湯', price: 45, emoji: '🌽', category: '小菜', available: true, desc: '濃郁奶香玉米濃湯，暖胃首選。' },
  { id: 8, name: '珍珠奶茶', price: 55, emoji: '🧋', category: '飲料', available: true, isDrink: true, desc: '濃郁奶茶搭配Q彈黑糖珍珠，經典手搖飲品。' },
  { id: 9, name: '古早味紅茶', price: 35, emoji: '🧊', category: '飲料', available: true, isDrink: true, desc: '茶香濃郁不苦澀，冰涼解渴。' },
  { id: 10, name: '手工豆花', price: 50, emoji: '🍮', category: '甜點', available: true, isDrink: true, desc: '綿密豆花配黑糖水，飯後甜點剛剛好。' },
  { id: 11, name: '招牌豚骨拉麵', price: 180, emoji: '🍜', category: '主餐', available: true, desc: '濃郁豚骨湯頭、叉燒與溏心蛋，拉麵店招牌。' },
  { id: 12, name: '辛味噌拉麵', price: 190, emoji: '🌶️', category: '主餐', available: true, desc: '味噌湯底帶點辣勁，配玉米與蔥花，越吃越暖。' }
];
const loadJson = (key, fallback) => {
  try { const v = JSON.parse(localStorage.getItem(key)); return v ?? fallback; }
  catch { return fallback; }
};
const menuData = ref(loadJson('restaurant-menu-v2', defaultMenu));
const saveMenu = () => localStorage.setItem('restaurant-menu-v2', JSON.stringify(menuData.value));

const categories = ['全部', '主餐', '小菜', '飲料', '甜點'];
const activeCategory = ref('全部');
const searchText = ref('');
const filteredMenu = computed(() => menuData.value.filter((item) =>
  (activeCategory.value === '全部' || item.category === activeCategory.value) &&
  item.name.includes(searchText.value.trim())
));

// 3. 選購彈窗：大小碗、辣度（飲料改選甜度）
const LARGE_EXTRA = 20; // 大碗加價，可自行調整
const selectedProduct = ref(null);
const selectedSize = ref('小碗');
const selectedFlavor = ref('不加辣');

const openProduct = (id) => {
  selectedProduct.value = menuData.value.find((item) => item.id === id) || null;
  selectedSize.value = '小碗';
  selectedFlavor.value = selectedProduct.value?.isDrink ? '正常甜' : '不加辣';
};
const closeProduct = () => { selectedProduct.value = null; };

const flavorOptions = computed(() =>
  selectedProduct.value?.isDrink ? ['正常甜', '半糖', '無糖'] : ['不加辣', '加辣']
);
const selectedUnitPrice = computed(() =>
  selectedProduct.value
    ? selectedProduct.value.price + (selectedSize.value === '大碗' ? LARGE_EXTRA : 0)
    : 0
);

// 4. 購物車狀態集中在 App.vue 管理
const cart = ref([]);
const toast = ref('');
let toastTimer = null;
const showToast = (msg) => {
  toast.value = msg;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { toast.value = ''; }, 2200);
};

const addToCart = () => {
  const p = selectedProduct.value;
  if (!p) return;
  const key = `${p.id}-${selectedSize.value}-${selectedFlavor.value}`;
  const existing = cart.value.find((item) => item.key === key);
  if (existing) {
    existing.qty += 1;
  } else {
    cart.value.push({
      key,
      id: p.id,
      name: p.name,
      size: selectedSize.value,
      flavor: selectedFlavor.value,
      unitPrice: selectedUnitPrice.value,
      qty: 1
    });
  }
  closeProduct();
  showToast(`已加入購物車：${p.name}（${selectedSize.value}・${selectedFlavor.value}）`);
};

const cartCount = computed(() => cart.value.reduce((sum, item) => sum + item.qty, 0));
const cartTotal = computed(() => cart.value.reduce((sum, item) => sum + item.unitPrice * item.qty, 0));

const changeQty = (key, delta) => {
  const item = cart.value.find((i) => i.key === key);
  if (!item) return;
  item.qty += delta;
  if (item.qty <= 0) cart.value = cart.value.filter((i) => i.key !== key);
};
const removeItem = (key) => { cart.value = cart.value.filter((i) => i.key !== key); };

// 5. 結帳與訂單成立
const orderNote = ref('');
const pickupNumber = ref('');
const lastOrder = ref(null);


// 6. 訂單紀錄與管理後台（本機模擬後端，資料存 localStorage）
const orders = ref(loadJson('restaurant-orders-v1', []));
const saveOrders = () => localStorage.setItem('restaurant-orders-v1', JSON.stringify(orders.value));
const newItem = ref({ name: '', price: 50, category: '主餐', emoji: '🍽️', desc: '' });
const addMenuItem = () => {
  if (!newItem.value.name.trim()) { showToast('請先輸入品項名稱'); return; }
  menuData.value.push({
    id: Date.now(), name: newItem.value.name.trim(), price: Number(newItem.value.price) || 0,
    category: newItem.value.category, emoji: newItem.value.emoji || '🍽️',
    desc: newItem.value.desc, available: true,
    isDrink: newItem.value.category === '飲料'
  });
  saveMenu();
  newItem.value = { name: '', price: 50, category: '主餐', emoji: '🍽️', desc: '' };
  showToast('品項已新增，前端菜單同步更新');
};
const toggleAvailable = (item) => { item.available = !item.available; saveMenu(); };
const removeMenuItem = (id) => { menuData.value = menuData.value.filter((i) => i.id !== id); saveMenu(); };
const resetMenu = () => { menuData.value = JSON.parse(JSON.stringify(defaultMenu)); saveMenu(); showToast('菜單已還原為預設品項'); };

const goToCheckout = () => {
  if (!cart.value.length) { showToast('購物車還是空的，先選一樣餐點吧'); return; }
  toast.value = '';
  currentPage.value = 'checkout';
  window.scrollTo(0, 0);
};
const goToMenu = () => {
  currentPage.value = 'menu';
  window.scrollTo(0, 0);
};
const submitOrder = () => {
  if (!cart.value.length) { showToast('購物車是空的，無法送出訂單'); return; }
  pickupNumber.value = String(Math.floor(100 + Math.random() * 900));
  lastOrder.value = {
    items: cart.value.map((i) => ({ ...i })),
    total: cartTotal.value,
    note: orderNote.value
  };
  orders.value.unshift({
    pickupNumber: pickupNumber.value,
    items: lastOrder.value.items,
    total: lastOrder.value.total,
    note: lastOrder.value.note,
    status: '待處理',
    createdAt: new Date().toLocaleString('zh-TW')
  });
  saveOrders();
  cart.value = [];
  orderNote.value = '';
  currentPage.value = 'success';
  window.scrollTo(0, 0);
};
</script>

<template>
  <div class="container">
    <!-- 首頁：點餐為主，3D 地圖為次要入口 -->
    <div v-if="currentPage === 'home'">
      <header class="hero">
        <div class="hero-emoji">🍜</div>
        <h1>拉麵店</h1>
        <p class="home-sub">招牌豚骨拉麵・現點現做</p>
      </header>

      <button class="order-cta" @click="goToMenu">🍽️ 開始點餐</button>

      <h2 class="section-title">招牌推薦</h2>
      <div class="feature-row">
        <button class="feature-card" @click="goToMenu">
          <span class="feature-emoji">🍜</span>
          <span class="feature-name">招牌豚骨拉麵</span>
          <span class="feature-price">$180</span>
        </button>
        <button class="feature-card" @click="goToMenu">
          <span class="feature-emoji">🌶️</span>
          <span class="feature-name">辛味噌拉麵</span>
          <span class="feature-price">$190</span>
        </button>
      </div>

      <a class="map-strip" href="https://judyweng1125.github.io/judy3D/?from=ramen" target="_blank" rel="noopener">
        <span class="map-strip-emoji">🗺️</span>
        <span class="map-strip-text">
          <strong>回到臺中 3D 探索地圖</strong>
          <small>從拉麵店走出來，繼續逛地標</small>
        </span>
        <span class="map-strip-arrow">›</span>
      </a>

      <button class="admin-link" @click="currentPage = 'admin'">店家管理後台</button>
    </div>

    <!-- 管理後台 -->
    <div v-else-if="currentPage === 'admin'">
      <header>
        <span class="back-link" @click="currentPage = 'home'">◄ 回首頁</span>
        <h1>店家管理後台</h1>
      </header>
      <p class="admin-note">本機模擬後端：修改會存在這台裝置的瀏覽器，前端菜單同步更新。正式版可再接 Supabase／Firebase。</p>

      <CheckoutSection title="➕ 新增品項">
        <div class="admin-form">
          <input v-model="newItem.name" placeholder="品項名稱" />
          <input v-model.number="newItem.price" type="number" min="0" placeholder="價格" />
          <select v-model="newItem.category">
            <option>主餐</option><option>小菜</option><option>飲料</option><option>甜點</option>
          </select>
          <input v-model="newItem.emoji" placeholder="圖示 emoji" maxlength="4" />
          <input v-model="newItem.desc" placeholder="品項說明" />
          <button class="submit-btn" @click="addMenuItem">新增到菜單</button>
        </div>
      </CheckoutSection>

      <CheckoutSection title="📋 品項管理">
        <ul class="cart-list">
          <li v-for="item in filteredMenu" :key="item.id" class="cart-item">
            <span>{{ item.emoji }} {{ item.name }}（{{ item.category }}）</span>
            <span class="admin-actions">
              $<input class="price-input" type="number" min="0" v-model.number="item.price" @change="saveMenu" />
              <button @click="toggleAvailable(item)">{{ item.available ? '下架' : '上架' }}</button>
              <button class="remove-btn" @click="removeMenuItem(item.id)">刪除</button>
            </span>
          </li>
        </ul>
        <button class="admin-link" @click="resetMenu">還原預設菜單</button>
      </CheckoutSection>

      <CheckoutSection title="🧾 訂單管理">
        <p v-if="!orders.length">目前還沒有訂單。</p>
        <ul v-else class="cart-list">
          <li v-for="order in orders" :key="order.pickupNumber + order.createdAt" class="cart-item">
            <span>
              <strong>#{{ order.pickupNumber }}</strong> ${{ order.total }}
              <span class="cart-option">{{ order.createdAt }}<span v-if="order.note">・{{ order.note }}</span></span>
            </span>
            <select v-model="order.status" @change="saveOrders">
              <option>待處理</option><option>製作中</option><option>可取餐</option><option>已完成</option>
            </select>
          </li>
        </ul>
      </CheckoutSection>
    </div>

    <!-- 畫面 A：菜單列表 -->
    <div v-else-if="currentPage === 'menu'">
      <header>
        <span class="back-link" @click="currentPage = 'home'">◄ 回首頁</span>
        <h1>線上點餐菜單</h1>
      </header>

      <input class="search-input" v-model="searchText" type="search" placeholder="搜尋餐點…" />
      <div class="btn-group category-group">
        <button v-for="cat in categories" :key="cat" :class="{ active: activeCategory === cat }" @click="activeCategory = cat">{{ cat }}</button>
      </div>

      <main id="menu-container">
        <ProductCard
          v-for="item in filteredMenu"
          :key="item.id"
          :id="item.id"
          :name="item.name"
          :price="item.price"
          :desc="item.desc"
          :emoji="item.emoji"
          :category="item.category"
          :available="item.available"
          @open="openProduct"
        />
        <p v-if="!filteredMenu.length" class="empty-text">找不到符合的餐點，換個關鍵字試試。</p>
      </main>

      <div class="floating-cart">
        <button class="btn-block" @click="goToCheckout">
          🛒 查看購物車 / 結帳<span v-if="cartCount">（{{ cartCount }} 項・${{ cartTotal }}）</span>
        </button>
      </div>
    </div>

    <!-- 畫面 B：結帳頁面 -->
    <div v-else-if="currentPage === 'checkout'">
      <header>
        <span class="back-link" @click="goToMenu">◄ 返回菜單</span>
        <h1>結帳與摘要</h1>
      </header>

      <main class="preorder-container">
        <CheckoutSection title="🛒 您的購物車">
          <p v-if="!cart.length">購物車是空的。</p>
          <ul v-else class="cart-list">
            <li v-for="item in cart" :key="item.key" class="cart-item">
              <div class="cart-info">
                <strong>{{ item.name }}</strong>
                <span class="cart-option">{{ item.size }}・{{ item.flavor }}</span>
                <span class="cart-price">${{ item.unitPrice * item.qty }}</span>
              </div>
              <div class="qty-controls">
                <button @click="changeQty(item.key, -1)" aria-label="減少數量">−</button>
                <span>{{ item.qty }}</span>
                <button @click="changeQty(item.key, 1)" aria-label="增加數量">＋</button>
                <button class="remove-btn" @click="removeItem(item.key)">刪除</button>
              </div>
            </li>
          </ul>
          <p class="cart-total">總計：<strong>${{ cartTotal }}</strong></p>
        </CheckoutSection>

        <CheckoutSection title="📝 訂單備註">
          <label class="note-label" for="order-note">備註（例如：不加香菜）</label>
          <input id="order-note" v-model="orderNote" type="text" placeholder="有什麼要交代店家的嗎？" />
        </CheckoutSection>

        <CheckoutSection
          title="🏠 取餐門市資訊"
          content="<p>門市名稱：勤益學區總店</p><p>門市地址：台中市太平區中山路二段 xxx 號</p><p>營業時間：11:00 - 20:30</p>"
        />

        <button class="submit-btn" @click="submitOrder">✅ 確認送出訂單</button>
      </main>
    </div>

    <!-- 畫面 C：訂單成立 -->
    <div v-else-if="currentPage === 'success'">
      <header>
        <h1>訂單已成立</h1>
      </header>
      <main class="success-box">
        <div class="success-icon">✅</div>
        <h2>訂單已成功送出！</h2>
        <p class="pickup">取餐號碼：<strong>{{ pickupNumber }}</strong></p>
        <ul v-if="lastOrder" class="cart-list">
          <li v-for="item in lastOrder.items" :key="item.key" class="cart-item">
            <span>{{ item.name }}（{{ item.size }}・{{ item.flavor }}）x {{ item.qty }}</span>
            <span>${{ item.unitPrice * item.qty }}</span>
          </li>
        </ul>
        <p v-if="lastOrder" class="cart-total">總計：<strong>${{ lastOrder.total }}</strong></p>
        <p v-if="lastOrder?.note" class="order-note">備註：{{ lastOrder.note }}</p>
        <button class="submit-btn" @click="goToMenu">回到菜單</button>
      </main>
    </div>

    <!-- 選購彈窗 -->
    <div v-if="selectedProduct" class="modal-mask" @click.self="closeProduct">
      <div class="modal" role="dialog" aria-modal="true" :aria-label="selectedProduct.name">
        <button class="modal-close" @click="closeProduct" aria-label="關閉">✕</button>
        <div class="modal-emoji">{{ selectedProduct.emoji }}</div>
        <h2>{{ selectedProduct.name }}</h2>
        <p class="modal-desc">{{ selectedProduct.desc }}</p>

        <p class="option-title">份量</p>
        <div class="btn-group">
          <button :class="{ active: selectedSize === '小碗' }" @click="selectedSize = '小碗'">小碗</button>
          <button :class="{ active: selectedSize === '大碗' }" @click="selectedSize = '大碗'">大碗 +${{ LARGE_EXTRA }}</button>
        </div>

        <p class="option-title">{{ selectedProduct.isDrink ? '甜度' : '辣度' }}</p>
        <div class="btn-group">
          <button
            v-for="opt in flavorOptions"
            :key="opt"
            :class="{ active: selectedFlavor === opt }"
            @click="selectedFlavor = opt"
          >{{ opt }}</button>
        </div>

        <button class="submit-btn" @click="addToCart">加入購物車・${{ selectedUnitPrice }}</button>
      </div>
    </div>

    <!-- 輕提示（取代 alert） -->
    <transition name="toast">
      <div v-if="toast" class="toast">{{ toast }}</div>
    </transition>
  </div>
</template>

<style scoped>
.container {
  max-width: 500px;
  margin: 0 auto;
  background-color: #f4f7f6;
  min-height: 100vh;
  padding: 20px;
  padding-bottom: 70px;
  box-sizing: border-box;
  font-family: 'Microsoft JhengHei', sans-serif;
}

header {
  text-align: center;
  border-bottom: 1px solid #eee;
  margin-bottom: 20px;
  padding-bottom: 10px;
  position: relative;
}

.floating-cart {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: calc(100% - 40px);
  max-width: 460px;
  z-index: 100;
}

.btn-block {
  display: block; width: 100%; text-align: center; padding: 12px; font-size: 1.1rem;
  background-color: #e67e22; color: white; border: none; border-radius: 5px; cursor: pointer;
  box-shadow: 0 4px 10px rgba(230,126,34,0.4);
}

.back-link {
  position: absolute; left: 0; top: 50%; transform: translateY(-50%);
  color: #3498db; cursor: pointer; font-size: 0.9rem; font-weight: bold;
}

.submit-btn {
  background-color: #2ecc71; color: white; border: none; padding: 12px;
  border-radius: 5px; width: 100%; font-size: 1.1rem; cursor: pointer; margin-top: 10px;
}
.submit-btn:hover { background-color: #27ae60; }

.cart-list { list-style: none; padding: 0; margin: 0; }
.cart-item {
  display: flex; justify-content: space-between; align-items: center; gap: 10px;
  padding: 10px 0; border-bottom: 1px solid #eee;
}
.cart-info { display: flex; flex-direction: column; gap: 2px; }
.cart-option { color: #888; font-size: 0.85rem; }
.cart-price { color: #e74c3c; font-weight: bold; }
.qty-controls { display: flex; align-items: center; gap: 8px; }
.qty-controls button {
  width: 30px; height: 30px; border: 1px solid #ccc; background: #fff;
  border-radius: 50%; cursor: pointer; font-size: 1rem; line-height: 1;
}
.qty-controls .remove-btn {
  width: auto; height: auto; border: none; background: none; color: #e74c3c; font-size: 0.85rem;
}
.cart-total { text-align: right; font-size: 1.3rem; color: #e74c3c; }

.note-label { display: block; margin-bottom: 8px; color: #555; }
#order-note {
  width: 100%; box-sizing: border-box; padding: 10px; font-size: 1rem;
  border: 1px solid #ccc; border-radius: 5px;
}

.success-box { text-align: center; background: #fff; border-radius: 12px; padding: 28px 20px; }
.success-icon { font-size: 3rem; }
.success-box h2 { color: #27ae60; }
.pickup { font-size: 1.4rem; }
.success-box .cart-list { text-align: left; }
.order-note { color: #666; }

.modal-mask {
  position: fixed; inset: 0; background: rgba(0,0,0,0.45); z-index: 200;
  display: flex; align-items: center; justify-content: center; padding: 20px;
}
.modal {
  position: relative; background: #fff; border-radius: 14px; padding: 24px;
  width: 100%; max-width: 420px; box-sizing: border-box;
  animation: modal-in 0.18s ease-out;
}
@keyframes modal-in { from { opacity: 0; transform: scale(0.96); } to { opacity: 1; transform: scale(1); } }
.modal-close {
  position: absolute; top: 10px; right: 12px; border: none; background: none;
  font-size: 1.1rem; cursor: pointer; color: #888;
}
.modal-emoji { font-size: 3rem; text-align: center; }
.modal h2 { text-align: center; margin: 8px 0 4px; }
.modal-desc { color: #777; text-align: center; margin: 0 0 16px; }
.option-title { font-weight: bold; margin: 14px 0 8px; }
.btn-group { display: flex; gap: 8px; flex-wrap: wrap; }
.btn-group button {
  flex: 1; padding: 10px; border: 1px solid #ccc; background: #fff;
  border-radius: 8px; cursor: pointer; font-size: 1rem; white-space: nowrap;
}
.btn-group button.active { background: #e67e22; border-color: #e67e22; color: #fff; font-weight: bold; }

.hero { border-bottom: none; margin-bottom: 6px; padding: 18px 0 4px; }
.hero-emoji { font-size: 3.2rem; line-height: 1; }
.hero h1 { margin: 8px 0 4px; font-size: 2rem; }
.home-sub { color: #888; margin: 0; }
.order-cta {
  display: block; width: 100%; padding: 18px; margin: 18px 0 26px;
  background: linear-gradient(135deg, #f39c12, #e67e22); color: #fff; border: none;
  border-radius: 16px; font-size: 1.3rem; font-weight: bold; cursor: pointer;
  box-shadow: 0 8px 20px rgba(230,126,34,0.4);
}
.order-cta:active { transform: scale(0.99); }
.section-title { font-size: 1.05rem; margin: 0 0 12px; color: #333; }
.feature-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 22px; }
.feature-card {
  display: flex; flex-direction: column; align-items: center; gap: 4px;
  background: #fff; border: 1px solid #f0e2d0; border-radius: 16px;
  padding: 20px 10px; cursor: pointer; box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  font-family: inherit;
}
.feature-emoji { font-size: 2.4rem; }
.feature-name { font-weight: bold; color: #333; font-size: 0.98rem; }
.feature-price { color: #e74c3c; font-weight: bold; }
.map-strip {
  display: flex; align-items: center; gap: 12px; text-decoration: none;
  background: #eaf2f8; border: 1px solid #d6eaf8; border-radius: 14px; padding: 14px 16px;
}
.map-strip-emoji { font-size: 1.7rem; }
.map-strip-text { flex: 1; display: flex; flex-direction: column; gap: 2px; color: #2c3e50; }
.map-strip-text small { color: #7a8a99; }
.map-strip-arrow { font-size: 1.6rem; color: #95a5b5; }
.admin-link { display: block; margin: 14px auto 0; border: none; background: none; color: #888; cursor: pointer; font-size: 0.9rem; text-decoration: underline; }
.admin-note { color: #888; font-size: 0.9rem; }
.admin-form { display: grid; gap: 10px; }
.admin-form input, .admin-form select { padding: 10px; font-size: 1rem; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; width: 100%; }
.admin-actions { display: flex; align-items: center; gap: 8px; }
.admin-actions button { border: 1px solid #ccc; background: #fff; border-radius: 5px; padding: 5px 10px; cursor: pointer; }
.admin-actions .remove-btn { border: none; color: #e74c3c; }
.price-input { width: 64px; padding: 5px; border: 1px solid #ccc; border-radius: 5px; }
.search-input { width: 100%; box-sizing: border-box; padding: 11px; font-size: 1rem; border: 1px solid #ccc; border-radius: 999px; margin-bottom: 12px; }
.category-group { margin-bottom: 16px; }
.empty-text { text-align: center; color: #888; padding: 24px 0; }

.toast {
  position: fixed; bottom: 84px; left: 50%; transform: translateX(-50%);
  background: rgba(0,0,0,0.82); color: #fff; padding: 10px 18px; border-radius: 999px;
  z-index: 300; font-size: 0.95rem; max-width: calc(100% - 40px); text-align: center;
}
@media (max-width: 480px) {
  .container { padding: 14px; padding-bottom: 84px; }
  header h1 { font-size: 1.5rem; }
  .modal-mask { padding: 12px; align-items: flex-end; }
  .modal { padding: 20px 16px; }
  .btn-group button { padding: 13px 8px; }
  .submit-btn, .btn-block { padding: 15px; }
  .qty-controls button { width: 38px; height: 38px; }
  .cart-item { align-items: flex-start; }
}
.toast-enter-active, .toast-leave-active { transition: opacity 0.25s; }
.toast-enter-from, .toast-leave-to { opacity: 0; }
</style>
