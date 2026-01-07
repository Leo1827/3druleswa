<template>
  <!-- SECCIÓN FULL COLOR 3D PRINTING -->
  <section class="bg-[#F5F8FA] px-6 md:px-20 py-20">
    <div
      class="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-16 items-center"
    >

      <!-- IMÁGENES SUPERPUESTAS -->
      <div class="relative md:w-1/2 flex justify-center">
        <!-- Imagen principal -->
        <img
          src="/images/person3.jpg"
          alt="Main image"
          class="w-50 max-w-sm rounded-2xl shadow-lg
                transition-transform duration-500
                hover:scale-105"
        />

        <!-- Imagen superior -->
        <img
          src="/images/person1.jpg"
          alt="Overlay image 1"
          class="absolute top-[-30px] right-[-20px]
                w-36 md:w-50 rounded-2xl shadow-xl
                transition-all duration-500 ease-out
                hover:-translate-y-2 hover:scale-105"
        />

        <!-- Imagen inferior -->
        <img
          src="/images/person2.jpg"
          alt="Overlay image 2"
          class="absolute bottom-[-30px] left-[-20px]
                w-32 md:w-50 rounded-2xl shadow-xl
                transition-all duration-500 ease-out
                hover:translate-y-2 hover:scale-105"
        />
      </div>


      <!-- Contenido -->
      <div class="space-y-8 text-[#1B1F3A]">
        <!-- Título -->
        <div class="space-y-3">
          <div class="flex items-center gap-3">
            <!-- Icono -->
            <span
              class="w-10 h-10 rounded-full bg-orange-500 flex items-center justify-center text-white"
            >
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
                  d="M12 6v6l4 2"
                />
              </svg>
            </span>

            <span class="text-sm uppercase tracking-widest text-gray-500">
              3D Technology
            </span>
          </div>

          <h2 class="text-3xl md:text-4xl font-extrabold leading-tight">
            Full Color 3D Printing
            <span class="block text-gray-500 font-semibold">
              For Everyone
            </span>
          </h2>
        </div>

        <!-- Descripción corta -->
        <p class="text-base text-gray-600 max-w-xl">
          We specialize in full color 3D scanning and printing, combining
          industry-leading equipment with high manufacturing standards to
          deliver exceptional results.
        </p>

        <!-- Lista con iconos -->
        <ul class="space-y-4">
          <li class="flex items-start gap-3">
            <span
              class="w-8 h-8 rounded-full bg-orange-100 text-orange-600 flex items-center justify-center"
            >
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none"
                viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round"
                  d="M5 13l4 4L19 7" />
              </svg>
            </span>
            <p class="text-gray-600">
              Mobile unit available — we can reach any location, anytime.
            </p>
          </li>

          <li class="flex items-start gap-3">
            <span
              class="w-8 h-8 rounded-full bg-orange-100 text-orange-600 flex items-center justify-center"
            >
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none"
                viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round"
                  d="M12 8v4l3 3" />
              </svg>
            </span>
            <p class="text-gray-600">
              Fast and stress-free scanning — takes around 10 minutes.
            </p>
          </li>

          <li class="flex items-start gap-3">
            <span
              class="w-8 h-8 rounded-full bg-orange-100 text-orange-600 flex items-center justify-center"
            >
              <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none"
                viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round"
                  d="M12 4v16m8-8H4" />
              </svg>
            </span>
            <p class="text-gray-600">
              Perfect for birthdays, weddings, graduations or any special
              moment worth remembering.
            </p>
          </li>
        </ul>

        <!-- Texto final -->
        <p class="text-sm text-gray-500 max-w-xl">
          Our mission is to make the process simple, meaningful and beautifully
          crafted. If you have any questions, feel free to contact us or visit
          our FAQ section.
        </p>
      </div>
    </div>
  </section>
</template>

