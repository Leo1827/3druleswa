<template>
  <div class="min-h-screen flex flex-col relative">
    <!-- Preloader -->
    <div
      v-if="isLoading"
      class="fixed inset-0 z-50 flex items-center justify-center bg-gray-900 text-white transition-opacity duration-700"
    >
      <div class="text-center">
        <div class="w-10 h-10 border-4 border-orange-500 border-t-transparent rounded-full animate-spin mx-auto mb-4"></div>
        <p class="text-lg font-semibold">Loading...</p>
      </div>
    </div>

    <Header />
    <Surgery />
    <Video />
    <About />
    <Footer />

    <!-- Scroll to Top Button -->
    <button
      v-show="showScrollTop"
      @click="scrollToTop"
      class="fixed bottom-6 right-6 z-50
            w-12 h-12 rounded-full
            bg-orange-500 hover:bg-orange-600
            text-white flex items-center justify-center
            shadow-lg transition-all duration-300
            hover:scale-110"
      aria-label="Scroll to top"
      >
      <!-- Icono flecha -->
      <svg
        xmlns="http://www.w3.org/2000/svg"
        class="w-5 h-5"
        fill="none"
        viewBox="0 0 24 24"
        stroke="currentColor"
        stroke-width="2"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M5 15l7-7 7 7"
        />
      </svg>
    </button>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import Header from '@/components/Header.vue'
import Surgery from '@/components/Surgery.vue'
import Video from '@/components/Video.vue'
import About from '@/components/About.vue'
import Footer from '@/components/Footer.vue'

const isLoading = ref(true)
const showScrollTop = ref(false)

const handleScroll = () => {
  showScrollTop.value = window.scrollY > 300
}

const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}

onMounted(() => {
  setTimeout(() => {
    isLoading.value = false
  }, 1500)

  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

