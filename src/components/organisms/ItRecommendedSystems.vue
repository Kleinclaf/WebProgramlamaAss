<script setup>
import thunder5060v25 from '@/assets/Tavs/thunder5060v25.png'
import dragon5060t25 from '@/assets/Tavs/dragon5060t25.png'
import dragon5060tv24 from '@/assets/Tavs/dragon5060tv24.png'
import dragon5060v20 from '@/assets/Tavs/dragon5060v20.png'
import phonix9060 from '@/assets/Tavs/phonix9060.png'

const systems = [
  {
    name: 'THUNDER-5060 V25',
    price: '36.499,00 TL',
    image: thunder5060v25,
    specs: [
      'INTEL-i5 12400F İşlemci',
      'GIGABYTE-Intel H610 Anakart',
      'GIGABYTE-GeForce RTX 3060 Ekran Kartı',
      'CORSAIR-16GB (2x8) RAM(Bellek)',
      'LEXAR-500GB M.2 2280 SSD',
    ],
  },
  {
    name: 'DRAGON-5060T V25',
    price: '47.165,78 TL',
    image: dragon5060t25,
    specs: [
      'INTEL-i5 12400F İşlemci',
      'MSI-Intel H610 Anakart',
      'MSI-GeForce RTX 5060 Ti Ekran Kartı',
      'CORSAIR-16GB (2x8) RAM(Bellek)',
      'LEXAR-500GB M.2 2280 SSD',
    ],
  },
  {
    name: 'DRAGON-5060T V24',
    price: '41.299,18 TL',
    image: dragon5060tv24,
    specs: [
      'INTEL-i5 12400F İşlemci',
      'GIGABYTE-Intel H610 Anakart',
      'GIGABYTE-GeForce RTX 5060 Ekran Kartı',
      'CORSAIR-16GB (2x8) RAM(Bellek)',
      'LEXAR-500GB M.2 2280 SSD',
    ],
  },
  {
    name: 'PHOENIX-5060 V20',
    price: '41.299,17 TL',
    image: dragon5060v20,
    specs: [
      'INTEL-Core Ultra 5 225F İşlemci',
      'ASUS-Intel H810 Anakart',
      'ASUS-GeForce RTX 5060 Ekran Kartı',
      'CORSAIR-16GB (2x8) RAM(Bellek)',
      'LEXAR-500GB M.2 2280 SSD',
    ],
  },
  {
    name: 'PHOENIX-9060XT V3',
    price: '43.499,43 TL',
    image: phonix9060,
    specs: [
      'AMD-Ryzen 5 7500F İşlemci',
      'ASUS-AMD A620 Anakart',
      'ASUS-Radeon RX 9060 XT Ekran Kartı',
      'KINGSTON-16GB (2x8) RAM(Bellek)',
      'WD-1TB M.2 2280 SSD',
    ],
  },
]
</script>

<template>
  <section class="systems-wrapper">
    <h2 class="page-title">Tavsiye Edilen Sistemler</h2>

    <div class="systems-grid">
      <article
        v-for="system in systems"
        :key="system.name"
        class="system-card"
      >
        <div class="image-placeholder">
          <img :src="system.image" :alt="system.name" />
        </div>

        <h3 class="system-name">
          {{ system.name }}
        </h3>

        <ul class="spec-list">
          <li v-for="(spec, i) in system.specs" :key="i">
            <span class="bullet">•</span>
            <span>{{ spec }}</span>
          </li>
        </ul>

        <div class="bottom-row">
          <div class="price">{{ system.price }}</div>
          <button type="button" class="add-cart-btn">
            Sepete Ekle
          </button>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.systems-wrapper {
  padding: 24px 32px 40px;
  background: #f5f5f5;
  min-height: 100%;
  box-sizing: border-box;
}

.page-title {
  font-size: 22px;
  font-weight: 700;
  margin-bottom: 18px;
  color: #111827;
}

.systems-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 18px;
}

.system-card {
  background: #ffffff;
  border-radius: 14px;
  padding: 14px 14px 16px;
  box-shadow: 0 4px 12px rgba(15, 23, 42, 0.12);
  display: flex;
  flex-direction: column;
  box-sizing: border-box;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.system-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(15, 23, 42, 0.16);
}

.image-placeholder {
  width: 100%;
  height: 190px;
  border-radius: 10px;
  background: #111827;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 10px;
  overflow: hidden;
}

/* asıl önemli kısım */
.image-placeholder img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.system-name {
  font-size: 16px;
  font-weight: 700;
  margin: 4px 0 8px;
  color: #111827;
}

.spec-list {
  list-style: none;
  padding: 0;
  margin: 0 0 12px;
  font-size: 13px;
  color: #374151;
}

.spec-list li {
  display: flex;
  gap: 6px;
  align-items: flex-start;
  margin-bottom: 4px;
}

.bullet {
  color: #f97316;
  margin-top: 1px;
}

.bottom-row {
  margin-top: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  font-size: 16px;
  font-weight: 700;
  color: #f97316;
}

.add-cart-btn {
  border: none;
  border-radius: 6px;
  padding: 7px 14px;
  background: #f7931d;
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, transform 0.1s ease;
}

.add-cart-btn:hover {
  background: #dd7a09;
  transform: translateY(-1px);
}
</style>
