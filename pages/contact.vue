<template>
  <div class="min-h-screen text-black relative">

    <!-- PRELOADER -->
    <div
      v-if="isLoading"
      class="fixed inset-0 z-50 flex items-center justify-center bg-gray-900 text-white"
    >
      <div class="text-center">
        <div
          class="w-10 h-10 border-4 border-orange-500 border-t-transparent
                 rounded-full animate-spin mx-auto mb-4"
        ></div>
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
        <h1 class="text-3xl md:text-5xl font-extrabold text-gray-200">
          Contact Us
        </h1>

        <p class="mt-6 py-4 text-sm md:text-lg text-gray-200">
          Have questions or want to book your 3D scan?  
          Send us a message and we’ll get back to you shortly.
        </p>

        <button
          class="mt-8 flex items-center mx-auto gap-3
                 bg-white hover:bg-gray-100
                 text-gray-900 font-semibold
                 px-6 py-3 rounded-full
                 shadow-md transition-transform duration-500
                 hover:scale-105"
        >
          <span>Get in Touch</span>

          <span
            class="w-9 h-9 rounded-full bg-orange-500
                   flex items-center justify-center text-white"
          >
            <svg xmlns="http://www.w3.org/2000/svg"
                 class="w-4 h-4"
                 fill="none" viewBox="0 0 24 24"
                 stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round"
                    d="M21 8V7a2 2 0 00-2-2h-1M3 8V7a2 2 0 012-2h1m14 12v-1a2 2 0 00-2-2h-1M3 17v-1a2 2 0 012-2h1m4-4h4" />
            </svg>
          </span>
        </button>
      </div>
    </section>

    <!-- CONTACT -->
    <section class="bg-[#f7f6f4] py-24 px-6 md:px-20">
        <div class="max-w-6xl mx-auto">

            <!-- GRID -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-16 items-start">

            <!-- LEFT INFO -->
            <div>
                <h3 class="text-2xl font-semibold text-gray-900 mb-6">
                    Talk To Us
                </h3>

                <p class="text-gray-600 leading-relaxed mb-10">
                    Lake Stevens WA,USA <br>
                    info@3druleswa.com
                </p>

                <h4 class="text-xl font-semibold text-gray-900 mb-4">
                    Síguenos
                </h4>

                <!-- SOCIAL ICONS -->
                <div class="flex gap-4 mb-10">
                    <a
                        v-for="icon in socials"
                        :key="icon.name"
                        :href="icon.link"
                        class="w-9 h-9 rounded-full border border-gray-300
                            flex items-center justify-center
                            text-gray-700 hover:bg-gray-900 hover:text-white
                            transition"
                    >
                        <component :is="icon.icon" class="w-4 h-4" />
                    </a>
                </div>

                <p class="text-sm text-gray-500">
                © 2026 Política de privacidad
                </p>
            </div>

            <!-- RIGHT FORM -->
            <div>
                <h3 class="text-2xl font-semibold text-gray-900 mb-6">
                    Get In Touch
                </h3>

                <form class="space-y-6">
                <input
                    type="text"
                    placeholder="Enter your Name"
                    class="w-full bg-gray-200/70 px-4 py-3
                        text-gray-800 placeholder-gray-500
                        focus:outline-none focus:ring-1 focus:ring-gray-400 border rounded-xl "
                />
                <input
                    type="text"
                    placeholder="Your location"
                    class="w-full bg-gray-200/70 px-4 py-3
                        text-gray-800 placeholder-gray-500
                        focus:outline-none focus:ring-1 focus:ring-gray-400 border rounded-xl "
                />
                <input
                    type="date"
                    placeholder="Date and time for your scanner"
                    class="w-full bg-gray-200/70 px-4 py-3
                        text-gray-800 placeholder-gray-500
                        focus:outline-none focus:ring-1 focus:ring-gray-400 border rounded-xl "
                />
                <input
                    type="number"
                    placeholder="Phone number"
                    class="w-full bg-gray-200/70 px-4 py-3
                        text-gray-800 placeholder-gray-500
                        focus:outline-none focus:ring-1 focus:ring-gray-400 border rounded-xl "
                />

                <input
                    type="email"
                    placeholder="Enter a valid email address"
                    class="w-full bg-gray-200/70 px-4 py-3
                        text-gray-800 placeholder-gray-500
                        focus:outline-none focus:ring-1 focus:ring-gray-400 border rounded-xl"
                />

                <textarea
                    rows="5"
                    placeholder="Enter your message"
                    class="w-full bg-gray-200/70 px-4 py-3
                        text-gray-800 placeholder-gray-500
                        focus:outline-none focus:ring-1 focus:ring-gray-400 border rounded-xl"
                ></textarea>

                <button
                    type="submit"
                    class="border border-gray-900 px-8 py-2 rounded-xl
                        text-gray-900 font-medium
                        hover:bg-gray-900 hover:text-white
                        transition"
                >
                    Enviar
                </button>
                </form>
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

import {
  Instagram,
  Facebook,
  MessageCircle
} from 'lucide-vue-next'

const isLoading = ref(true)
const showScrollTop = ref(false)

const socials = [
  { name: 'Instagram', link: '#', icon: Instagram },
  { name: 'Facebook', link: '#', icon: Facebook }
]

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
