<script setup>
import { ref } from 'vue'
import ItRegister from './components/organisms/ItRegister.vue'
import Sidebar from './components/organisms/Sidebar.vue'
import ItHeader from './components/organisms/ItHeader.vue'
import ItSlider from './components/organisms/ItSlider.vue'
import ItProduct from './components/organisms/ItProduct.vue'
import ItFooter from './components/organisms/ItFooter.vue'
import ItLogin from './components/organisms/ItLogin.vue'
import ItCart from './components/organisms/ItCart.vue'
import ItAccountModal from './components/organisms/ItAccountModal.vue'
import ItCampaigns from './components/organisms/ItCampaigns.vue'
import ItRecommendedSystems from './components/organisms/ItRecommendedSystems.vue' 

const headerRef = ref(null)
const sliderRef = ref(null)
const footerRef = ref(null)

const selectedComponent = ref('slider')
const showAccountModal = ref(false)

function scrollToSection(section) {
  if (section === 'header' && headerRef.value) {
    headerRef.value.scrollIntoView({ behavior: 'smooth' })
  } else if (section === 'slider' && sliderRef.value) {
    sliderRef.value.scrollIntoView({ behavior: 'smooth' })
  } else if (section === 'footer' && footerRef.value) {
    footerRef.value.scrollIntoView({ behavior: 'smooth' })
  }
}

function handleSelectComponent(section) {
  if (section === 'account') {
    showAccountModal.value = true
    return
  }

  if (
    section === 'login' ||
    section === 'signup' ||
    section === 'product' ||
    section === 'cart' ||
    section === 'campaigns' ||
    section === 'systems' 
  ) {
    selectedComponent.value = section
  } else {
    selectedComponent.value = 'slider'
    scrollToSection(section)
  }
}
</script>

<template>
  <div class="page-container">
    <div ref="headerRef">
      <ItHeader />
    </div>
    <div class="main-layout">
      <Sidebar @selectComponent="handleSelectComponent" />

     <main class="main-content">
  <div v-if="selectedComponent === 'slider'" ref="sliderRef">
    <ItSlider />
  </div>

  <div v-else-if="selectedComponent === 'campaigns'">
    <ItCampaigns />
  </div>

  <div v-else-if="selectedComponent === 'systems'">
    <ItRecommendedSystems />
  </div>

  <div v-else-if="selectedComponent === 'login'">
    <ItLogin />
  </div>

  <div v-else-if="selectedComponent === 'signup'">
    <ItRegister />
  </div>

  <div v-else-if="selectedComponent === 'product'">
    <ItProduct />
  </div>

  <div v-else-if="selectedComponent === 'cart'">
    <ItCart />
  </div>
</main>

    </div>

    <div ref="footerRef">
      <ItFooter />
    </div>
    <ItAccountModal
  v-if="showAccountModal"
  @close="showAccountModal = false"
/>

  </div>
</template>

<style>
.main-layout {
  display: flex;
}

.main-content {
  flex: 1;
  background: white;
  padding: 20px 0;
}
</style>
