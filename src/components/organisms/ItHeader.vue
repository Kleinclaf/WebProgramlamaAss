<script setup>
import { ref } from 'vue'
import itopyaLogo from '../../assets/itopya-logo.png'


const props = defineProps({
  logoText: { type: String, default: 'ITOPYA.com' },
  subLogoText: { type: String, default: "Türkiye'nin Bilgisayarı" },
  navLinks: {
    type: Array,
    default: () => [
      'Tavsiye Sistemler',
      'Kendin Topla',
      'Mağazalarımız',
      'Hakkımızda',
      "Nvidia Studio PC'ler",
    ],
  }
})

const searchText = ref('')

function handleSearch() {
  console.log('Arama:', searchText.value)
}

function handleLoginClick() {
  emit('go-login')
}
</script>

<template>
  <header class="it-header">
    <div class="left">
      <div class="logo-image-box">
        <img :src="itopyaLogo" alt="İtopya Logo" class="itopya-logo" />
      </div>
    </div>
    <div class="center">
      <div class="search-row">
        <input
          v-model="searchText"
          type="text"
          class="search-input"
          placeholder="Anahtar Kelime, model #veya ürün #"
        />
        <button type="button" class="search-btn" @click="handleSearch">
          Ara
        </button>
      </div>

      <nav class="nav-row">
        <a
          v-for="item in navLinks"
          :key="item"
          href="#"
          class="nav-link"
        >
          {{ item }}
        </a>
      </nav>
    </div>
    <div class="right">
  <button
    class="user-link"
    type="button"
    @click="handleLoginClick"
  >
    👤 Merhaba, Giriş Yapın
  </button>

  <div class="cart-link">
    🛒 Alışveriş Sepeti
  </div>
  </div>  
  </header>
</template>

<style scoped>
.it-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #022737;
  color: #ffffff;
  padding: 8px 20px;
  font-family: Arial, sans-serif;
  font-size: 12px;
}

.left {
  display: flex;
  align-items: center;
}

.logo-image-box {
  display: flex;
  align-items: center;
}

.itopya-logo {
  height: 45px;
  object-fit: contain;
}

.center {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.search-row { display: flex; }

.search-input {
  flex: 1;
  padding: 6px 8px;
  border: none;
  outline: none;
  border-radius: 3px 0 0 3px;
}

.search-btn {
  border: none;
  padding: 0 14px;
  border-radius: 0 3px 3px 0;
  background-color: #f7931d;
  color: #fff;
  cursor: pointer;
}

.nav-row {
  display: flex;
  gap: 12px;
  margin-top: 4px;
}

.nav-link {
  text-decoration: none;
  color: #fff;
  font-size: 12px;
}

.nav-link:hover {
  text-decoration: underline;
}

.right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 4px;
}

.user-link,
.cart-link {
  white-space: nowrap;
  font-size: 12px;
}
</style>
