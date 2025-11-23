<script setup>
import { ref, computed } from 'vue'
import imgFront from '@/assets/urun1/Baslangic.png'


const unitPrice = 80799
const quantity = ref(1)
const totalPrice = computed(() => unitPrice * quantity.value)
function formatPrice(value) {
  return value.toLocaleString('tr-TR') + ' TL'
}

function clearCart() {
  quantity.value = 0
}

function removeItem() {
  quantity.value = 0
}

function goToAddress() {
  alert('Adres seçimi adımına geçildi (dummy).')
}
</script>

<template>
  <div class="cart-page">
    <div class="breadcrumb">Anasayfa / Sepetim</div>
    <div class="steps">
      <div class="step active">
        <div class="icon">🛒</div>
        <div class="label">Sepetim</div>
      </div>
      <div class="connector"></div>
      <div class="step">
        <div class="icon">🏠</div>
        <div class="label">Adres Seçimi</div>
      </div>
      <div class="connector"></div>
      <div class="step">
        <div class="icon">💳</div>
        <div class="label">Ödeme</div>
      </div>
    </div>

    <h1 class="title">SEPETİM</h1>

    <div class="content">
      <!-- sol: ürün listesi -->
      <div class="left">
        <button class="link-btn" @click="clearCart">Sepeti Boşalt</button>

        <div class="cart-card" v-if="quantity > 0">
          <div class="item-left">
            <button class="delete-btn" @click="removeItem">✖</button>
            <img :src="imgFront" alt="MSI Katana" class="product-img" />
          </div>

          <div class="item-middle">
            <div class="sku">KATANA 17HX B14WGK-046XTR</div>
            <div class="name">
              MSI KATANA 17 HX B14WGK-046XTR Intel Core i7 14650HX 32GB 1TB
              SSD RTX5070 Freedos 17.3" QHD 240Hz Gaming Notebook
            </div>
            <div class="brand">MSI</div>

            <div class="qty-row">
              <span>Adet</span>
              <select v-model.number="quantity">
                <option v-for="n in 5" :key="n" :value="n">{{ n }}</option>
              </select>
            </div>

            <button class="detail-link">ÜRÜN DETAY</button>
          </div>

          <div class="item-right">
            <div class="item-price">{{ formatPrice(unitPrice) }}</div>
          </div>
        </div>

        <div v-else class="empty-text">
          Sepetinizde ürün bulunmamaktadır.
        </div>
      </div>

      <!-- sag: sipariş özeti kismi-->
      <div class="right">
        <div class="summary-card">
          <div class="summary-header">Sipariş Özeti</div>

          <div class="summary-line">
            <span>{{ quantity }} Adet</span>
          </div>

          <div class="summary-total">
            <div class="total-value">{{ formatPrice(totalPrice) }}</div>
            <div class="total-note">KDV DAHİL</div>
          </div>

          <button class="address-btn" @click="goToAddress">
            Adres Seçimine Geç
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.cart-page {
  padding: 24px 40px;
  background: #f5f5f5;
  min-height: 500px;
  box-sizing: border-box;
}

.breadcrumb {
  font-size: 13px;
  color: #666;
  margin-bottom: 12px;
}

.title {
  font-size: 22px;
  letter-spacing: 1px;
  margin-bottom: 16px;
}

.steps {
  display: flex;
  align-items: center;
  margin-bottom: 24px;
}

.step {
  display: flex;
  flex-direction: column;
  align-items: center;
  opacity: 0.6;
}

.step.active {
  opacity: 1;
}

.icon {
  width: 60px;
  height: 60px;
  border-radius: 999px;
  border: 3px dashed #f7931d;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f7931d;
  color: #fff;
  font-size: 26px;
  margin-bottom: 4px;
}

.step:not(.active) .icon {
  background: #ffe0b8;
  border-color: #ffe0b8;
}

.label {
  font-size: 13px;
}

.connector {
  flex: 1;
  height: 2px;
  background: #ffd6a3;
  margin: 0 16px;
}

.content {
  display: flex;
  gap: 24px;
}
.left {
  flex: 2;
}

.link-btn {
  border: none;
  background: none;
  color: #006bb3;
  text-decoration: underline;
  cursor: pointer;
  margin-bottom: 10px;
}

.cart-card {
  background: #fff;
  border-radius: 10px;
  padding: 16px 20px;
  display: flex;
  gap: 16px;
  align-items: center;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.08);
}

.item-left {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.delete-btn {
  border: none;
  background: #ff6666;
  color: #fff;
  border-radius: 4px;
  width: 28px;
  height: 28px;
  cursor: pointer;
}

.product-img {
  width: 120px;
  height: auto;
}

.item-middle {
  flex: 1;
}

.sku {
  font-size: 11px;
  color: #888;
}

.name {
  font-weight: 600;
  font-size: 14px;
  margin: 4px 0;
}

.brand {
  font-size: 13px;
  text-decoration: underline;
  margin-bottom: 10px;
}

.qty-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  margin-bottom: 10px;
}

.qty-row select {
  padding: 4px 8px;
  border-radius: 4px;
  border: 1px solid #ccc;
}

.detail-link {
  border: none;
  background: none;
  text-decoration: underline;
  cursor: pointer;
  font-size: 13px;
}

.item-right {
  min-width: 120px;
  text-align: right;
  font-weight: 600;
}

.item-price {
  font-size: 15px;
}

.empty-text {
  padding: 20px;
  background: #fff;
  border-radius: 8px;
}
.right {
  flex: 1;
}

.summary-card {
  background: #fff;
  border-radius: 10px;
  padding: 16px 18px;
  box-shadow: 0 0 4px rgba(0, 0, 0, 0.08);
}

.summary-header {
  font-weight: 600;
  margin-bottom: 8px;
  color: #f7931d;
  text-decoration: underline;
}

.summary-line {
  font-size: 13px;
  margin-bottom: 10px;
}

.summary-total {
  border-top: 1px solid #eee;
  padding-top: 10px;
  margin-bottom: 14px;
}

.total-value {
  font-size: 20px;
  font-weight: 700;
}

.total-note {
  font-size: 12px;
}

.address-btn {
  width: 100%;
  padding: 10px 0;
  border-radius: 6px;
  border: none;
  background: #f7931d;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
}
</style>
