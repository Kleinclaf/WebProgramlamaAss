<script setup>
const props = defineProps({
  categoryLinks: {
    type: Array,
    default: () => [
      'İşlemci',
      'Anakart',
      'RAM',
      'Ekran Kartı',
      'Bilgisayar Kasaları',
      'Powersupply',
      'Monitör',
      'Klavye',
      'Mouse',
      'Kulaklık'
    ]
  },
  itopyaLinks: {
    type: Array,
    default: () => [
      'Hakkımızda',
      'Kariyer',
      'Mağazalarımız',
      'Tavsiye Sistemler',
      'Bilgisayar Toplama',
      'Gaming Notebooklar',
      'Gaming Monitörler',
      'Gaming Bilgisayar'
    ]
  },
  customerLinks: {
    type: Array,
    default: () => [
      'İptal ve İade Koşulları',
      'Garanti Koşulları',
      'Sıkça Sorulan Sorular',
      'KVKK Aydınlatma Metni',
      'Çerez Politikası',
      'Mesafeli Satış Sözleşmesi',
      'Gizlilik Politikamız',
      'Satış Sonrası Destek'
    ]
  },
  phoneText: {
    type: String,
    default: '0850 259 26 96'
  },
})

function scrollTop() {
  if (typeof window !== 'undefined') {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}
</script>

<template>
  <footer class="footer">
    <div class="footer-top">
      <div class="footer-columns">
        <div class="footer-col">
          <h4 class="footer-title">KATEGORİLER</h4>
          <ul class="footer-list">
            <li
              v-for="item in categoryLinks"
              :key="item"
            >
              <a href="#" class="footer-link">{{ item }}</a>
            </li>
          </ul>
        </div>
        <div class="footer-col">
          <h4 class="footer-title">ITOPYA.COM</h4>
          <ul class="footer-list">
            <li
              v-for="item in itopyaLinks"
              :key="item"
            >
              <a href="#" class="footer-link">{{ item }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-col">
          <h4 class="footer-title">MÜŞTERİ HİZMETLERİ</h4>
          <ul class="footer-list">
            <li
              v-for="item in customerLinks"
              :key="item"
            >
              <a href="#" class="footer-link">{{ item }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-col footer-col-right">
          <div class="phone-box">
            <div class="phone-label">Müşteri Hizmetleri</div>
            <div class="phone-number">{{ phoneText }}</div>
            <div class="phone-info">
              Hafta içi her gün 09:00 - 18:00 arası
            </div>
          </div>

          <div class="social-row">
            <button class="social-btn">f</button>
            <button class="social-btn">X</button>
            <button class="social-btn">IG</button>
            <button class="social-btn">YT</button>
            <button class="social-btn">TT</button>
          </div>

          <div class="mini-logo">
            ITOPYA.com<br />
            <span class="mini-copy">© 2025 Tüm hakları saklıdır.</span>
          </div>
        </div>
      </div>
    </div>
    <button
      class="scroll-top-btn"
      type="button"
      @click="scrollTop"
    >
      ↑
    </button>
  </footer>
</template>

<style scoped>
.footer {
  background: #f6f6f6;
  border-top: 1px solid #ddd;
  margin-top: 40px;
  position: relative;
  font-family: Arial, sans-serif;
}

.footer-top {
  padding: 24px 40px 16px;
}

.footer-columns {
  display: flex;
  gap: 40px;
  align-items: flex-start;
}

.footer-col {
  flex: 1;
}

.footer-col-right {
  max-width: 260px;
  text-align: right;
}

.footer-title {
  font-size: 13px;
  letter-spacing: 0.06em;
  margin: 0 0 10px;
  font-weight: 700;
}

.footer-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-link {
  display: block;
  font-size: 13px;
  color: #444;
  text-decoration: none;
  margin-bottom: 4px;
}

.footer-link:hover {
  text-decoration: underline;
}
.phone-box {
  margin-bottom: 12px;
}

.phone-label {
  font-size: 11px;
  color: #777;
}

.phone-number {
  font-size: 20px;
  font-weight: 700;
  margin: 2px 0;
}

.phone-info {
  font-size: 11px;
  color: #777;
}

.social-row {
  display: flex;
  justify-content: flex-end;
  gap: 6px;
  margin: 10px 0;
}

.social-btn {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 1px solid #ccc;
  background: white;
  font-size: 11px;
  cursor: pointer;
}

.social-btn:hover {
  background: #eee;
}

.mini-logo {
  font-size: 12px;
  margin-top: 8px;
}

.mini-copy {
  font-size: 11px;
  color: #777;
}


.cookie-box {
  max-width: 520px;
  background: #ffffff;
  border-radius: 24px;
  padding: 8px 14px;
  font-size: 11px;
  border: 1px solid #ddd;
}

.cookie-link {
  margin-left: 6px;
  color: #ff9800;
  text-decoration: none;
}

.cookie-link:hover {
  text-decoration: underline;
}

.scroll-top-btn {
  position: fixed;
  right: 24px;
  bottom: 24px;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: none;
  background: #ff9800;
  color: #fff;
  cursor: pointer;
  font-size: 18px;
}
</style>
