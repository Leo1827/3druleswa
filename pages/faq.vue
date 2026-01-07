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
          FAQ
        </h1>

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

    <section class="bg-[#f7f6f4] py-24 px-6 md:px-20">
  <div class="max-w-4xl mx-auto">

    <!-- TITLE -->
    <h2 class="text-center text-4xl font-semibold text-gray-900 mb-16">
      FAQ
    </h2>

    <!-- FAQ LIST -->
    <div class="divide-y divide-gray-300">

      <div
        v-for="(faq, index) in faqs"
        :key="index"
        class="py-6"
      >
        <!-- QUESTION -->
        <button
          @click="activeFaq = activeFaq === index ? null : index"
          class="w-full flex justify-between items-center
                 text-left text-gray-900 font-medium
                 text-lg hover:text-gray-700 transition"
        >
          <span>{{ faq.question }}</span>
          <ChevronRight
            class="w-5 h-5 text-gray-600
                    transition-transform duration-300"
            :class="activeFaq === index ? 'rotate-90 text-gray-900' : ''"
            />

        </button>

        <!-- ANSWER -->
        <div
          v-show="activeFaq === index"
          class="mt-4 text-gray-600 leading-relaxed pr-6"
        >
          <p v-for="(line, i) in faq.answer" :key="i" class="mb-3">
            {{ line }}
          </p>
        </div>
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
import { ChevronRight } from 'lucide-vue-next'
import { ref, onMounted, onUnmounted } from 'vue'
const activeFaq = ref(null)

const faqs = [
  {
    question: "What material are the figures made of?",
    answer: [
      "CJP full color sandstone.",
      "The figures have a duration of several decades and require no maintenance."
    ]
  },
  {
    question: "What size are the figures?",
    answer: [
      "The figures can be printed in various sizes.",
      "We recommend printing at 7 inches in height to achieve better details and colors."
    ]
  },
  {
    question: "Bride",
    answer: [
      "Wedding dresses are a challenge due to their fabrics and sizes.",
      "We recommend:",
      "• NO transparent fabrics",
      "• NO shiny fabrics",
      "• NO very fluffy fabrics",
      "Recommended hairstyles include hair up or braids.",
      "Blonde or light hair is easier to scan than dark hair."
    ]
  },
  {
    question: "Babies and pets?",
    answer: [
      "To ensure high quality, our scanning process requires the model to remain still for at least 5 minutes.",
      "Due to movement limitations, we cannot scan babies or pets."
    ]
  },
  {
    question: "Figure costs",
    answer: [
      "We offer fixed prices for our 7-inch full color figures.",
      "Travel costs may vary depending on your location."
    ]
  },
  {
    question: "Additional costs",
    answer: [
      "Travel costs are calculated from Lake Stevens, WA 98258.",
      "Depending on the distance, travel fees will be added to the final price.",
      "Shipping costs are included in the price of each figure.",
      "Please contact us for more information."
    ]
  },
  {
    question: "Tattoos?",
    answer: [
      "Tattoos are welcome.",
      "The results are fantastic and highly detailed."
    ]
  },
  {
    question: "Is the scanner lights dangerous for my eyes or skin?",
    answer: [
      "Our scanner is specifically designed for people.",
      "The lights emitted are 100% safe for both eyes and skin."
    ]
  },
  {
    question: "I want to be scanned with my whole family",
    answer: [
      "That’s an excellent idea.",
      "Please keep in mind that children are smaller, and some details may be lost.",
      "For best results, we recommend scanning no more than two people at a time."
    ]
  },
  {
    question: "My special event will be far away and at night",
    answer: [
      "No problem at all.",
      "Contact us and we will arrive at a time that is comfortable for you."
    ]
  }
]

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