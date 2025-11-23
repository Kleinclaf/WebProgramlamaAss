<script setup>
import { ref, computed } from 'vue'
import slide1 from '../../assets/slides/anabanne-1-797957.jpg'
import slide2 from '../../assets/slides/samet-jankovic-friday-anabanner-ed47c4.jpg'
import slide3 from '../../assets/slides/yusuf-kayaalp-friday-3-anabanner-95d73f.jpg'
import slide4 from '../../assets/slides/hangionur-friday-3-anabanner-ff43c6.jpg'
import slide5 from '../../assets/slides/alper-bicen-buzzer-anabanner-513496.jpg'
import slide6 from '../../assets/slides/zenith-friday-2-anabanner-0cf60a.jpg'
import slide7 from '../../assets/slides/su-rpriz-sistemler-anabanner-ac6864.jpg'

const slides = [
  { id: 1, src: slide1 },
  { id: 2, src: slide2 },
  { id: 3, src: slide3 },
  { id: 4, src: slide4 },
  { id: 5, src: slide5 },
  { id: 6, src: slide6 },
  { id: 7, src: slide7 }
]

const current = ref(0)

function nextSlide() {
  current.value = (current.value + 1) % slides.length
}

function prevSlide() {
  current.value =
    current.value === 0 ? slides.length - 1 : current.value - 1
}

setInterval(nextSlide, 4000)
</script>

<template>
  <div class="slider">
    <img :src="slides[current].src" class="slide-img" />

    <button class="nav left" @click="prevSlide">‹</button>
    <button class="nav right" @click="nextSlide">›</button>
  </div>
</template>

<style scoped>
.slider {
  position: relative;
  width: 100%;
  height: 400px;
  overflow: hidden;
  margin: 0 !important;
  padding: 0 !important;
}


.slide-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background: rgba(0,0,0,0.4);
  border: none;
  color: white;
  font-size: 40px;
  padding: 10px;
  cursor: pointer;
  z-index: 10;
}

.left { left: 10px; }
.right { right: 10px; }
</style>
