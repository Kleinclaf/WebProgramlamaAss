<script setup>
const emit = defineEmits(['close'])
</script>

<template>
  <!-- ARKA PLAN -->
  <div class="backdrop" @click.self="emit('close')">
    <!-- KART -->
    <div class="modal">
      <div class="header">
        <div class="avatar">
          <span>👤</span>
        </div>
        <div class="user-info">
          <div class="hello">Merhaba,</div>
          <div class="name">Emrecan Kadırdağ</div>
        </div>

        <button class="close-btn" @click="emit('close')">✖</button>
      </div>

      <ul class="menu">
        <li>Siparişlerim</li>
        <li>Alışveriş Listelerim</li>
        <li>Hesap Ayarlarım</li>
        <li>Adres Bilgilerim</li>
        <li>İptal ve İade İşlemlerim</li>
        <li>İletişim</li>
      </ul>

      <button class="logout">
        Çıkış Yap ⮐
      </button>
    </div>
  </div>
</template>

<style scoped>
.backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding-top: 80px;
  z-index: 999;
}

.modal {
  width: 320px;
  background: #ffffff;
  border-radius: 10px;
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.2);
  overflow: hidden;
  font-size: 14px;
}

.header {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 16px;
  background: #003b4a;
  color: #fff;
  position: relative;
}

.avatar {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  border: 2px solid #fff;
  display: flex;
  align-items: center;
  justify-content: center;
}

.user-info .hello {
  font-size: 12px;
}

.user-info .name {
  font-weight: 600;
}

.close-btn {
  position: absolute;
  right: 10px;
  top: 8px;
  border: none;
  background: none;
  color: #fff;
  font-size: 16px;
  cursor: pointer;
}

.menu {
  list-style: none;
  padding: 10px 16px;
  margin: 0;
}

.menu li {
  padding: 8px 0;
  cursor: pointer;
}

.menu li:hover {
  color: #f7931d;
}

.logout {
  width: 100%;
  padding: 10px 16px;
  border: none;
  border-top: 1px solid #eee;
  background: #fff6f6;
  color: #c0392b;
  text-align: left;
  cursor: pointer;
  font-weight: 600;
}
</style>
