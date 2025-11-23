<script setup>
</script>

<template>
  <aside class="sidebar">
    <h3 class="title">Component Listesi</h3>

    <nav class="menu">
      <button class="menu-item" @click="$emit('selectComponent', 'slider')">
        Ana Slider
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'header')">
        Header
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'account')">
        Hesabım
      </button>
      <button class="menu-item" @click="$emit('selectComponent', 'systems')">
       Tavsiye Sistemler
       </button>


      <button class="menu-item" @click="$emit('selectComponent', 'campaigns')">
        Kampanyalar
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'login')">
        Giriş Yap
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'cart')">
        Sepetim
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'signup')">
        Kayıt Ol
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'product')">
        Ürünler
      </button>

      <button class="menu-item" @click="$emit('selectComponent', 'footer')">
        Footer
      </button>
    </nav>
  </aside>
</template>

<style scoped>
.sidebar {
  width: 240px;
  background: linear-gradient(180deg, #001f29 0%, #012f3d 100%);
  padding: 20px;
  border-right: 1px solid #0a475a;
  height: 100vh;
  color: white;
  box-shadow: 4px 0 10px rgba(0, 0, 0, 0.25);
}

.title {
  font-size: 18px;
  font-weight: 800;
  margin-bottom: 18px;
  letter-spacing: 1px;
  border-bottom: 1px solid rgba(255,255,255,0.2);
  padding-bottom: 8px;
}

.menu {
  display: flex;
  flex-direction: column;
}

.menu-item {
  width: 100%;
  padding: 12px;
  margin: 6px 0;
  background: rgba(255, 255, 255, 0.06);
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  text-align: left;
  font-size: 14px;
  transition: 0.25s ease;
}

.menu-item:hover {
  background: rgba(255, 255, 255, 0.15);
  transform: translateX(4px);
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.2);
}
</style>
