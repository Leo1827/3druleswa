<template>
  <!-- ABOUT US -->
  <section class="bg-white px-6 md:px-20 py-20">
    <div class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-14 items-center">

      <!-- Imagen / Card -->
      <div class="relative">
        <div class="bg-white rounded-3xl shadow-xl overflow-hidden max-w-sm">
          <img
            src="/images/person2.jpg"
            alt="About us"
            class="w-full h-60 object-cover"
          />

          <div class="p-5">
            <h4 class="text-sm font-semibold text-gray-900">
              Transforming Ideas Into Reality
            </h4>
            <p class="text-xs text-gray-500 mt-1">
              We are a family company, specialized in 3D printing, we have decided to focus on full 
              color printing of people, we want to take photography to the next level.
            </p>
            <button
              class="mt-4 flex items-center gap-3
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
          </div>
        </div>
      </div>

      <!-- Texto -->
      <div class="space-y-8">
        <span class="inline-block text-xl font-semibold text-orange-600 uppercase">
          About Us
        </span>

        <h2 class="text-3xl md:text-4xl font-extrabold text-gray-900 leading-tight">
          A Premier Name in <br />
          Full Color 3D Scanning <br />
          & Printing
        </h2>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <!-- Our Vision -->
          <div>
            <h3 class="text-lg font-semibold text-gray-900 mb-2">
              Our Vision
            </h3>
            <p class="text-sm text-gray-600 leading-relaxed">
              To make full color 3D scanning accessible to everyone, capturing
              special moments with precision, quality, and innovation.
            </p>
          </div>

          <!-- Our Mission -->
          <div>
            <h3 class="text-lg font-semibold text-gray-900 mb-2">
              Our Mission
            </h3>
            <p class="text-sm text-gray-600 leading-relaxed">
              We deliver high-quality 3D services using cutting-edge technology,
              ensuring fast, reliable, and stress-free experiences for our clients.
            </p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>
