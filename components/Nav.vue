<template>
  <header class="fixed top-4 left-0 w-full z-50 px-12">
    <nav
      class="max-w-8xl mx-auto bg-white/60 backdrop-blur-xl rounded-full shadow-md px-8 py-2 flex items-center justify-between"
    >
      <!-- Logo -->
      <div class="relative flex items-center gap-2">
        <!-- Logo -->
        <RouterLink to="/" class="block">
          <img
            src="/images/logo.jpg"
            alt="Logo"
            class="h-10 rounded-full transition-transform duration-500 hover:scale-105"
          />
        </RouterLink>

        <!-- Texto -->
        <span class="text-gray-700 font-bold text-sm whitespace-nowrap">
          www.3druleswa.com
        </span>
        
      </div>


      <!-- Links Desktop -->
      <div class="hidden md:flex items-center space-x-14 text-xl text-gray-700">
        <RouterLink to="/" :class="linkClass('/')">Home</RouterLink>
        <RouterLink to="/services" :class="linkClass('/services')">Services</RouterLink>
        <RouterLink to="/contact" :class="linkClass('/contact')">Contact</RouterLink>
        <RouterLink to="/faq" :class="linkClass('/faq')">FAQ</RouterLink>
      </div>

      <!-- CTA Desktop -->
      <div class="hidden md:flex items-center gap-3">
        <!-- Instagram -->
        <a
          href="#"
          aria-label="Instagram"
          class="w-9 h-9 rounded-full
                bg-white/60 backdrop-blur
                border border-black
                flex items-center justify-center
                text-black
                hover:bg-black hover:text-white
                transition-transform duration-500
                hover:scale-105"
        >
          <svg xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="currentColor"
              class="w-4 h-4">
            <path d="M7.75 2C4.57 2 2 4.57 2 7.75v8.5C2 19.43 4.57 22 7.75 22h8.5C19.43 22 22 19.43 22 16.25v-8.5C22 4.57 19.43 2 16.25 2h-8.5zM12 7.1a4.9 4.9 0 110 9.8 4.9 4.9 0 010-9.8zm5.35-.7a1.15 1.15 0 110 2.3 1.15 1.15 0 010-2.3zM12 9.2a2.8 2.8 0 100 5.6 2.8 2.8 0 000-5.6z"/>
          </svg>
        </a>

        <!-- Facebook -->
        <a
          href="#"
          aria-label="Facebook"
          class="w-9 h-9 rounded-full
                bg-white/60 backdrop-blur
                border border-black
                flex items-center justify-center
                text-black
                hover:bg-black hover:text-white
                transition-transform duration-500
                hover:scale-105"
        >
          <svg xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="currentColor"
              class="w-4 h-4">
            <path d="M22 12a10 10 0 10-11.5 9.9v-7h-2v-3h2v-2.3c0-2 1.2-3.1 3-3.1.9 0 1.8.1 1.8.1v2h-1c-1 0-1.3.6-1.3 1.2V12h2.3l-.4 3h-1.9v7A10 10 0 0022 12z"/>
          </svg>
        </a>
      </div>

      <!-- Botón hamburguesa -->
      <button
        @click="open = !open"
        class="md:hidden text-gray-800 focus:outline-none"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path
            v-if="!open"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M4 6h16M4 12h16M4 18h16"
          />
          <path
            v-else
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M6 18L18 6M6 6l12 12"
          />
        </svg>
      </button>
    </nav>

    <!-- Menú móvil -->
    <div
      v-if="open"
      class="md:hidden mt-3 mx-4 bg-white rounded-2xl shadow-lg p-6 flex flex-col space-y-4 text-gray-700"
    >
      <RouterLink to="/" @click="open=false" :class="mobileLink('/')">Home</RouterLink>
      <RouterLink to="/services" @click="open=false" :class="mobileLink('/services')">Services</RouterLink>
      <RouterLink to="/contact" @click="open=false" :class="mobileLink('/contact')">Contact</RouterLink>
      <RouterLink to="/faq" @click="open=false" :class="mobileLink('/faq')">FAQ</RouterLink>

    </div>
  </header>
</template>

<script setup>
  import { ref } from 'vue'
  import { useRoute } from 'vue-router'

  const open = ref(false)
  const route = useRoute()

  const linkClass = (path) => [
    'relative pb-1 transition',
    route.path === path
      ? 'text-orange-600 after:absolute after:left-0 after:-bottom-1 after:w-full after:h-[2px] after:bg-orange-600'
      : 'hover:text-orange-600'
  ]

  const mobileLink = (path) => [
    route.path === path
      ? 'text-orange-600 font-semibold'
      : 'text-gray-700'
  ]
</script>

