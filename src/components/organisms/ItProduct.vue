<script setup>
import { ref } from 'vue'
import imgFront from '@/assets/urun1/Baslangic.png'
import imgAngle from '@/assets/urun1/ikinci.png'
import imgTop from '@/assets/urun1/ucuncu.png'
import imgSide from '@/assets/urun1/dorduncu.png'
import imgBack from '@/assets/urun1/son.png'



const images = [imgFront, imgAngle, imgTop, imgSide, imgBack]
const activeIndex = ref(0)

function setImage(i) {
  activeIndex.value = i
}

function next() {
  activeIndex.value = (activeIndex.value + 1) % images.length
}

function prev() {
  activeIndex.value =
    activeIndex.value === 0 ? images.length - 1 : activeIndex.value - 1
}
const product = {
  name:
    'MSI KATANA 17 HX B14WGK-046XTR Intel Core i7 14650HX 32GB 1TB SSD RTX5070 Freedos 17.3" QHD 240Hz Gaming Notebook',
  code: 'KATANA 17HX B14WGK-046XTR',
  price: '102.581,01 TL',
  basketPrice: '80.799,00 TL',
  gain: '21.782,01 TL',
  rating: 4.5,
  reviewsCount: 7,
  features: [
    { label: 'İşlemci Modeli', value: 'Core i7 14650HX' },
    { label: 'GPU Model', value: 'GeForce RTX 5070' },
    { label: 'Mevcut RAM Bellek', value: '32GB (16GB x2)' },
    { label: 'Ekran Boyutu', value: '17.3"' },
    { label: 'İşletim Sistemi', value: 'FreeDos' },
  ],
}
</script>

<template>
  <div class="product-page">
    <div class="left">
      <div class="breadcrumb">Anasayfa / Bilgisayar / Notebook</div>

      <div class="slider-wrapper">
        <button class="arrow left" @click="prev">‹</button>

        <div class="main-image">
          <img :src="images[activeIndex]" alt="MSI Katana 17 HX" />
        </div>

        <button class="arrow right" @click="next">›</button>
      </div>

      <div class="thumb-row">
        <button
          v-for="(img, i) in images"
          :key="i"
          class="thumb-btn"
          :class="{ active: i === activeIndex }"
          @click="setImage(i)"
        >
          <img :src="img" alt="MSI Katana küçük" />
        </button>
      </div>
    </div>
    <div class="right">
      <div class="top-row">
        <span class="category">Notebook</span>
        <span class="product-code">Ürün Kodu: {{ product.code }}</span>
      </div>

      <h1 class="product-title">
        {{ product.name }}
      </h1>

      <div class="rating-row">
        <div class="stars">★★★★☆</div>
        <span class="rating-text">
          {{ product.reviewsCount }} Yorum Yaz
        </span>
      </div>

      <div class="price-layout">
        <div class="price-box">
          <div class="gain">
            Kazancınız <span>{{ product.gain }}</span>
          </div>

          <div class="price">{{ product.price }}</div>

          <div class="basket-price">
            Sepette <span>{{ product.basketPrice }}</span>
          </div>
        </div>
        <div class="actions">
          <button class="add-cart-btn">Sepete Ekle</button>

          <div class="action-links">
            <button class="ghost-btn">Listeye Ekle</button>
            <button class="ghost-btn">Karşılaştır</button>
          </div>

          <div class="installment-box">
            <div class="installment-title">Taksit Seçenekleri</div>
            <div class="installment-text">
              Taksit seçeneklerini görüntülemek için Sepete Ekle butonuna tıklayınız.
            </div>
          </div>
        </div>
      </div>

      <div class="features-box">
        <h3>Öne Çıkan Özellikler</h3>
        <ul>
          <li v-for="f in product.features" :key="f.label">
            <span class="label">{{ f.label }}</span>
            <span class="value">{{ f.value }}</span>
          </li>
        </ul>
        <button class="details-btn">Tüm Özellikleri Gör</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.product-page {
  display: flex;
  gap: 40px;
  padding: 30px 40px;
  background: #fff;
  box-sizing: border-box;
}
.left {
  flex: 1.1;
}

.breadcrumb {
  font-size: 12px;
  color: #777;
  margin-bottom: 12px;
}

.slider-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.main-image {
  border-radius: 10px;
  border: 1px solid #eee;
  padding: 16px;
  background: #fff;
  width: 100%;
  text-align: center;
}

.main-image img {
  max-width: 100%;
  height: auto;
}

.arrow {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  border: none;
  background: none;
  font-size: 36px;
  color: #f7931d;
  cursor: pointer;
}

.arrow.left {
  left: -20px;
}

.arrow.right {
  right: -20px;
}

.thumb-row {
  display: flex;
  gap: 12px;
  margin-top: 16px;
}

.thumb-btn {
  flex: 1;
  border-radius: 8px;
  border: 1px solid #eee;
  padding: 4px;
  background: #fff;
  cursor: pointer;
}

.thumb-btn img {
  width: 100%;
  height: 70px;
  object-fit: contain;
}

.thumb-btn.active {
  border-color: #f7931d;
}
.right {
  flex: 1;
}

.top-row {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  margin-bottom: 6px;
}

.category {
  font-weight: 600;
}

.product-code {
  color: #666;
}

.product-title {
  font-size: 18px;
  font-weight: 600;
  margin: 4px 0 10px;
}

.rating-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}

.stars {
  color: #fbbf24;
  font-size: 16px;
}

.rating-text {
  font-size: 13px;
}

.price-layout {
  display: flex;
  gap: 24px;
  align-items: flex-start;
  margin-bottom: 20px;
}

.price-box {
  border-radius: 8px;
  background: #fff7eb;
  padding: 16px 20px;
  min-width: 260px;
}

.gain {
  font-size: 13px;
  margin-bottom: 6px;
}

.gain span {
  color: #e11d48;
  font-weight: 600;
}

.price {
  font-size: 22px;
  font-weight: 700;
  color: #e67e00;
  margin-bottom: 4px;
}

.basket-price {
  font-size: 13px;
}

.basket-price span {
  color: #16a34a;
  font-weight: 600;
}

.actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.add-cart-btn {
  width: 210px;
  padding: 11px 0;
  border-radius: 4px;
  border: none;
  background: #f7931d;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
}

.action-links {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.ghost-btn {
  width: 210px;
  padding: 8px 0;
  border-radius: 4px;
  border: 1px solid #ddd;
  background: #fff;
  font-size: 13px;
  cursor: pointer;
}

.installment-box {
  border-radius: 8px;
  border: 1px solid #eee;
  padding: 10px 12px;
  font-size: 12px;
  width: 210px;
}

.installment-title {
  font-weight: 600;
  margin-bottom: 4px;
}
.features-box {
  border-radius: 8px;
  border: 1px solid #e5e7eb;
  padding: 14px 16px;
}

.features-box h3 {
  margin: 0 0 8px;
  font-size: 15px;
}

.features-box ul {
  list-style: none;
  padding: 0;
  margin: 0 0 10px;
}

.features-box li {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  padding: 4px 0;
}

.label {
  color: #555;
}

.value {
  font-weight: 600;
}

.details-btn {
  padding: 8px 12px;
  border-radius: 4px;
  border: 1px solid #ddd;
  background: #fff;
  font-size: 13px;
  cursor: pointer;
}
</style>
