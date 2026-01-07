<template>
  <div class="min-h-screen text-black relative">

    <!-- PRELOADER -->
    <div
      v-if="isLoading"
      class="fixed inset-0 z-50 flex items-center justify-center bg-gray-900 text-white"
    >
      <div class="text-center">
        <div class="w-10 h-10 border-4 border-orange-500 border-t-transparent rounded-full animate-spin mx-auto mb-4"></div>
        <p class="text-lg font-semibold">Loading...</p>
      </div>
    </div>

    <!-- HERO -->
    <section
      class="relative min-h-[120vh] bg-cover bg-center flex items-center justify-center"
      style="background-image: url('/images/back.jpeg')"
    >
      <div class="absolute inset-0 bg-black/60"></div>

      <Nav />

      <div class="relative z-10 text-center max-w-4xl px-6">
        <h1 class="text-3xl text-gray-200 md:text-5xl font-extrabold leading-tight">
          Services <br /> For Everyone
        </h1>


        <p class="mt-6 pb-4 text-sm md:text-lg text-gray-200">
          When you want to have your 7-inch figure in full color, contact us and you can have your model 
          to commemorate your special occasion. 100% mobile and without complications 24 hours a day, 
          365 days a year anywhere in the state of Washington (extra charge). Don’t forget to visit our 
          FAQ section to receive advice on how to prepare for your scan, all the things you should keep in 
          mind and we will always be attentive to your messages.
        </p>
        <RouterLink to="/contact">
            <button
                class="flex items-center mx-auto gap-3
                    bg-white hover:bg-gray-100
                    text-gray-900 font-semibold
                    px-6 py-3 rounded-full
                    shadow-md
                    transition-transform duration-500
                    hover:scale-105"
            >
                <span>Contact</span>

                <!-- Icono teléfono -->
                <span
                class="w-9 h-9 rounded-full
                        bg-orange-500
                        flex items-center justify-center
                        text-white"
                >
                <svg xmlns="http://www.w3.org/2000/svg"
                    class="w-4 h-4"
                    fill="none"
                    viewBox="0 0 24 24"
                    stroke="currentColor"
                    stroke-width="2">
                    <path stroke-linecap="round" stroke-linejoin="round"
                        d="M3 5a2 2 0 012-2h2.28a1 1 0 01.95.68l1.2 3.6a1 1 0 01-.27 1.05l-1.5 1.5a16 16 0 006.6 6.6l1.5-1.5a1 1 0 011.05-.27l3.6 1.2a1 1 0 01.68.95V19a2 2 0 01-2 2h-1C9.72 21 3 14.28 3 6V5z" />
                </svg>
                </span>
            </button>
        </RouterLink>
      </div>
    </section>

    <!-- SERVICES -->
    <section class=" py-24 px-6 md:px-20">
      <div class="max-w-7xl mx-auto">

        <div class="text-center max-w-3xl mx-auto mb-16">
          <h2 class="text-3xl md:text-5xl font-extrabold">
            Our 3D Services
          </h2>
          <p class="mt-4 text-gray-500 py-4">
            Full color 3D scanning and printing with professional quality.
          </p>
        </div>

        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">

          <!-- Card -->
          <div
            class="bg-white/10 backdrop-blur-xl border border-white/10
                   rounded-3xl p-6 shadow-lg hover:bg-white/15 transition-transform duration-500
                  hover:scale-105"
          >
            <h3 class="text-lg font-semibold mb-2">3D Scanning</h3>
            <p class="text-sm text-gray-500">
              High precision full color 3D scanning in less than 10 minutes.
            </p>
          </div>

          <div
            class="bg-white/10 backdrop-blur-xl border border-white/10
                   rounded-3xl p-6 shadow-lg hover:bg-white/15 transition-transform duration-500
                  hover:scale-105"
          >
            <h3 class="text-lg font-semibold mb-2">3D Printing</h3>
            <p class="text-sm text-gray-500">
              Realistic full color 3D printed figures with high detail.
            </p>
          </div>

          <div
            class="bg-white/10 backdrop-blur-xl border border-white/10
                   rounded-3xl p-6 shadow-lg hover:bg-white/15 transition-transform duration-500
                  hover:scale-105"
          >
            <h3 class="text-lg font-semibold mb-2">Mobile Unit</h3>
            <p class="text-sm text-gray-500">
              We travel to any location for events and special moments.
            </p>
          </div>

          <div
            class="bg-white/10 backdrop-blur-xl border border-white/10
                   rounded-3xl p-6 shadow-lg hover:bg-white/15 transition-transform duration-500
                  hover:scale-105"
          >
            <h3 class="text-lg font-semibold mb-2">Home Delivery</h3>
            <p class="text-sm text-gray-500">
              Receive your figure at home within 2–4 weeks.
            </p>
          </div>

        </div>
      </div>
    </section>

    <Footer />

    <!-- SCROLL TOP -->
    <button
      v-show="showScrollTop"
      @click="scrollToTop"
      class="fixed bottom-6 right-6 z-50
             w-12 h-12 rounded-full
             bg-orange-500 hover:bg-orange-600
             text-white flex items-center justify-center
             shadow-lg transition"
    >
      ↑
    </button>

  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Nav from '@/components/Nav.vue'
import Footer from '@/components/Footer.vue'

const isLoading = ref(true)
const showScrollTop = ref(false)

const handleScroll = () => {
  showScrollTop.value = window.scrollY > 300
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  setTimeout(() => (isLoading.value = false), 1200)
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
