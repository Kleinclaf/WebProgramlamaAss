<script setup>
import { ref } from 'vue'
import Sidebar from '@/components/organisms/Sidebar.vue'
import ItSlider from '@/components/organisms/ItSlider.vue'
import ItFooter from '@/components/organisms/ItFooter.vue'

const sliderRef = ref(null)
const footerRef = ref(null)

function scrollToSection(section) {
  if (section === 'slider' && sliderRef.value) {
    sliderRef.value.scrollIntoView({ behavior: 'smooth' })
  } else if (section === 'footer' && footerRef.value) {
    footerRef.value.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="page-container">
    <div class="main-layout">
      <Sidebar @selectComponent="scrollToSection" />

      <div class="main-content">
        <div ref="sliderRef">
          <ItSlider />
        </div>
      </div>
    </div>

    <div ref="footerRef">
      <ItFooter />
    </div>
  </div>
</template>

<style scoped>
.page-container {
  background: #fff;
}

.main-layout {
  display: flex;
  align-items: flex-start;
}

.main-content {
  flex: 1;
  min-height: 400px;
  background: #fff;
}
</style>
