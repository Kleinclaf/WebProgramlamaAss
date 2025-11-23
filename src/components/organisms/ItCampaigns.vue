<script setup>
import msiImage from '@/assets/urun1/Baslangic.png'

import kamp1 from '@/assets/campW/anakart.png' // MSI PRO B850-S
import kamp2 from '@/assets/campW/fan.png'     // NZXT T120
import kamp3 from '@/assets/campW/kasaa.png'   // PHOENIX-5060 kasa
import kamp4 from '@/assets/campW/klav.png'    // Razer Ornata V3

const orangeCards = [
  {
    type: 'firsat',
    title:
      'MSI PRO B850-S WIFI6E 8200MHz OC DDR5 Soket AM5 M.2 USB-C HDMI ATX Anakart',
    oldPrice: '11.431,80 TL',
    price: '10.319,00 TL',
    discount: '%9,73 İNDİRİM',
    image: kamp1,
    brand: 'MSI',
  },
  {
    type: 'flash',
    title:
      'MSI KATANA 17 HX B14WGK-046XTR i7 14650HX 32GB 1TB SSD RTX5070 17.3" QHD 240Hz Gaming Notebook',
    oldPrice: '102.581,01 TL',
    price: '80.799,00 TL',
    discount: '%21,7 İNDİRİM',
    image: msiImage,
    brand: 'MSI',
  },
]

// Alttaki mor 3’lü kampanya kismi
const purpleCards = [
  {
    title: 'NZXT T120 120mm Beyaz Kule Tipi İşlemci Soğutucu',
    oldPrice: '2.200 TL',
    price: '1.749 TL',
    discount: '%20,5 İNDİRİM',
    brand: 'NZXT',
    image: kamp2,
  },
  {
    title: 'Razer Ornata V3 X Low Profile Membrane Türkçe RGB Gaming Klavye',
    oldPrice: '2.261,58 TL',
    price: '1.399,00 TL',
    discount: '%38,14 İNDİRİM',
    brand: 'RAZER',
    image: kamp4,
  },
  {
    title:
      'PHOENIX-5060 V25 Core Ultra 5 225F / RTX 5060 8GB / 16GB / 1TB NVMe / OEM',
    oldPrice: '42.999 TL',
    price: '37.999 TL',
    discount: '%11,6 İNDİRİM',
    brand: 'INTEL / ASUS',
    image: kamp3,
  },
]
</script>

<template>
  <div class="campaign-page">
    <section class="orange-row">
      <article
        v-for="(card, index) in orangeCards"
        :key="'orange-' + index"
        :class="['orange-card', card.type]"
      >

        <template v-if="card.type === 'firsat'">
          <header class="firsat-header">
            <div class="firsat-logo">
              <span class="line1">FIRSAT</span>
              <span class="line2">MODU</span>
            </div>

            <button class="firsat-btn">
              Tüm Ürünleri<br />Gör
              <span class="arrow">➜</span>
            </button>

            <div class="firsat-discount">
              {{ card.discount }}
            </div>
          </header>

          <div class="firsat-body">
            <div class="firsat-image">
              <img :src="card.image" :alt="card.title" />
            </div>

            <div class="firsat-info">
              <div class="firsat-title">
                {{ card.title }}
              </div>

              <div class="firsat-prices">
                <span class="old-price">{{ card.oldPrice }}</span>
                <span class="price">{{ card.price }}</span>
              </div>

              <div class="firsat-brand">{{ card.brand }}</div>
              <button class="add-cart-btn-small">
                Sepete Ekle
              </button>
            </div>
          </div>
        </template>

        <!-- turuncu flash indirim -->
        <template v-else>
          <header class="orange-header">
            <div class="left">
              <span class="flash-label">FLASH ÜRÜN</span>
              <span class="limited">Sınırlı Süre</span>
            </div>

            <div class="timer">18 : 45 : 27</div>

            <div class="discount-circle">
              {{ card.discount }}
            </div>
          </header>

          <div class="orange-body">
            <div class="orange-image">
              <img :src="card.image" :alt="card.title" />
            </div>

            <div class="orange-info">
              <h3 class="orange-title">
                {{ card.title }}
              </h3>

              <div class="orange-prices">
                <span class="old-price">{{ card.oldPrice }}</span>
                <span class="price">{{ card.price }}</span>
              </div>
              <div class="orange-brand">{{ card.brand }}</div>
              <button class="add-cart-btn-small">
                Sepete Ekle
              </button>
            </div>
          </div>
        </template>
      </article>
    </section>

    <!--3 lü mor firsat kismi -->
    <section class="purple-section">
      <div
        v-for="(item, index) in purpleCards"
        :key="'purple-' + index"
        class="purple-card"
      >
        <div class="purple-header">
          <span class="flash-label">FLASH ÜRÜN</span>
          <span class="limited">Sınırlı Süre</span>
          <span class="timer">22 : 10 : 05</span>

          <span class="discount-pill">
            {{ item.discount }}
          </span>
        </div>

        <div class="purple-image">
          <img :src="item.image" :alt="item.title" />
        </div>

        <div class="purple-title">
          {{ item.title }}
        </div>

        <div class="purple-prices">
          <span class="old-price">{{ item.oldPrice }}</span>
          <span class="price">{{ item.price }}</span>
        </div>

        <div class="purple-brand">
          {{ item.brand }}
        </div>

        <!-- mor firsatlari sepete ekle-->
        <button class="add-cart-btn-small purple-cart-btn">
          Sepete Ekle
        </button>
      </div>
    </section>
  </div>
</template>

<style scoped>
.campaign-page {
  padding: 24px 40px 36px;
  background: #f3f3f3;
  box-sizing: border-box;
}
.orange-row {
  max-width: 1100px;
  margin: 0 auto 24px;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
}

/* Ortak kart yapısı */
.orange-card {
  border-radius: 16px;
  padding: 18px 20px;
  box-sizing: border-box;
  min-height: 220px;
  color: #fff;
}

.orange-card.firsat {
  background: radial-gradient(circle at top, #7a35ff 0, #3a0080 40%, #1a0035 100%);
  position: relative;
  overflow: hidden;
}
.orange-card.flash {
  background: linear-gradient(135deg, #ff8a00, #ff4d00);
  box-shadow: 0 8px 18px rgba(0, 0, 0, 0.2);
}

/* firsat kismi */
.firsat-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.firsat-logo {
  font-weight: 800;
  font-size: 16px;
  line-height: 1;
}

.firsat-logo .line1 {
  display: block;
}

.firsat-logo .line2 {
  display: block;
}

.firsat-btn {
  flex: 1;
  margin: 0 16px;
  padding: 8px 12px;
  border-radius: 16px;
  border: none;
  background: #ffd400;
  color: #000;
  font-weight: 700;
  font-size: 13px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.firsat-btn .arrow {
  margin-left: 6px;
}

.firsat-discount {
  background: #ffffff;
  color: #9f2a00;
  border-radius: 999px;
  padding: 6px 10px;
  font-size: 11px;
  font-weight: 700;
}

.firsat-body {
  margin-top: 10px;
  display: flex;
  gap: 16px;
  align-items: center;
}

.firsat-image {
  width: 190px;
  height: 120px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.firsat-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.firsat-info {
  flex: 1;
}

.firsat-title {
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 8px;
}

.firsat-prices {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin-bottom: 4px;
}

.old-price {
  font-size: 12px;
  text-decoration: line-through;
  opacity: 0.9;
}

.price {
  font-size: 18px;
  font-weight: 700;
  background: #ffd400;
  color: #000;
  padding: 2px 10px;
  border-radius: 4px;
}

.firsat-brand {
  margin-top: 4px;
  font-size: 13px;
  font-weight: 600;
}
.orange-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
  font-size: 12px;
  margin-bottom: 10px;
}

.orange-header .left {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.flash-label {
  font-weight: 700;
}

.limited {
  font-size: 11px;
}

.timer {
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.17);
}

.discount-circle {
  position: absolute;
  right: 0;
  top: -4px;
  transform: translateY(-50%);
  background: #fff;
  color: #ff4d00;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 700;
}

.orange-body {
  display: flex;
  align-items: center;
  gap: 18px;
}

.orange-image {
  flex-shrink: 0;
  width: 180px;
  height: 120px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.orange-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.orange-info {
  flex: 1;
}

.orange-title {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 8px;
}

.orange-prices {
  display: flex;
  align-items: baseline;
  gap: 10px;
  margin-bottom: 4px;
}

.orange-brand {
  margin-top: 4px;
  font-size: 13px;
  font-weight: 600;
}
.purple-section {
  max-width: 1100px;
  margin: 0 auto;
  padding: 18px 20px 20px;
  border-radius: 18px;
  background: radial-gradient(circle at top, #6d2bff 0, #25003b 55%, #120019 100%);
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  color: #fff;
  box-sizing: border-box;
}

.purple-card {
  background: rgba(0, 0, 0, 0.15);
  border-radius: 12px;
  padding: 12px 14px 14px;
  box-sizing: border-box;
  position: relative;
}

.purple-header {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 11px;
  margin-bottom: 6px;
}

.discount-pill {
  margin-left: auto;
  background: #ffefc4;
  color: #9f2a00;
  padding: 4px 8px;
  border-radius: 999px;
  font-size: 10px;
  font-weight: 700;
}

.purple-image {
  margin-top: 4px;
  height: 110px;
  border-radius: 10px;
  border: 1px dashed rgba(255, 255, 255, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.purple-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.purple-title {
  margin-top: 8px;
  font-size: 12px;
}

.purple-prices {
  margin-top: 8px;
  display: flex;
  align-items: baseline;
  gap: 8px;
}

.purple-brand {
  margin-top: 6px;
  font-size: 11px;
  text-align: right;
}

/* sepete ekle */
.add-cart-btn-small {
  margin-top: 8px;
  padding: 6px 14px;
  border-radius: 4px;
  border: none;
  background: #f7931d;
  color: #fff;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  display: inline-block;
}

.add-cart-btn-small:hover {
  background: #ffa733;
}

.purple-cart-btn {
  float: right;
}
</style>
