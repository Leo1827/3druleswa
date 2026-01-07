<template>
  <div class="font-[Barlow]">
    <!-- NAV -->
    <Nav />

    <!-- HERO -->
    <section
      class="relative min-h-[120vh] bg-cover bg-center flex items-center justify-center text-white"
      style="background-image: url('/images/back.jpeg')"
    >
      <!-- Overlay oscuro -->
      <div class="absolute inset-0 bg-black/60"></div>

      <!-- Texto centrado -->
      <div class="relative z-10 text-center max-w-4xl px-6">
        <h1 class="text-3xl md:text-7xl font-extrabold leading-tight">
          Full Color 3D Printing <br />
          For Everyone
        </h1>

        <p class="mt-6 text-sm md:text-lg text-gray-200">
          We are a company focused on full color 3D scanning and printing,
          using the best equipment in the industry and high manufacturing standards.
          With our mobile unit we can reach any place at any time.
        </p>
      </div>

      <!-- Mensaje flotante -->
      <div
        class="absolute bottom-56 left-1/2 -translate-x-1/2
               w-full max-w-8xl px-8"
      >
        <div
          class="flex flex-col md:flex-row items-center justify-between gap-4 p-6 text-white"
        >
          <h2 class="text-2xl text-gray-200">
            Every special moment is a good time. 
          </h2>
          <RouterLink to="/contact">
            <button
              class="flex items-center gap-3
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
      </div>

      <!-- Cards inferiores -->
      <div class="absolute bottom-6 left-1/2 -translate-x-1/2 w-full max-w-8xl px-12">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-white">
          <!-- Card 1 -->
          <div
            class="bg-white/5 backdrop-blur-xl
                   rounded-2xl p-6 shadow-xl
                   hover:bg-white/10 transition"
          >
            <!-- Icono -->
            <div class="mb-4">
              <div
                class="w-10 h-10 rounded-full bg-orange-600/20
                       flex items-center justify-center"
              >
                <svg xmlns="http://www.w3.org/2000/svg"
                     class="h-5 w-5 text-orange-400"
                     fill="none" viewBox="0 0 24 24"
                     stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                        d="M12 11c0 1.657-1.343 3-3 3s-3-1.343-3-3
                           1.343-3 3-3 3 1.343 3 3z" />
                </svg>
              </div>
            </div>

            <h3 class="text-lg font-semibold mb-2">
              Let's Meet
            </h3>

            <p class="text-sm text-gray-200 leading-relaxed">
              We arrive with our mobile unit fully prepared to scan quickly
              and professionally in less than 10 minutes.
            </p>
          </div>

          <!-- Card 2 -->
          <div
            class="bg-white/5 backdrop-blur-xl
                   rounded-2xl p-6 shadow-xl
                   hover:bg-white/10 transition"
          >
            <!-- Icono -->
            <div class="mb-4">
              <div
                class="w-10 h-10 rounded-full bg-orange-600/20
                       flex items-center justify-center"
              >
                <svg xmlns="http://www.w3.org/2000/svg"
                     class="h-5 w-5 text-orange-400"
                     fill="none" viewBox="0 0 24 24"
                     stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                        d="M3 7l9 6 9-6M3 17l9 6 9-6" />
                </svg>
              </div>
            </div>

            <h3 class="text-lg font-semibold mb-2">
              Receive It At Home
            </h3>

            <p class="text-sm text-gray-200 leading-relaxed">
              Receive your full color figure at home in 2–4 weeks,
              crafted with industry-leading quality.
            </p>
          </div>

        </div>
      </div>

    </section>
  </div>
</template>

<script setup>
import Nav from '@/components/Nav.vue'
</script>
