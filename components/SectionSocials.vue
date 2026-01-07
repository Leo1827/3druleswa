<template>
    <div
    class="w-full mx-auto px-6 py-10
            bg-black backdrop-blur-md 
            rounded-2xl text-white"
    >
    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">

        <!-- Columna izquierda: Texto -->
        <div>
        <h2 class="text-2xl md:text-4xl font-extrabold mb-4">
            The 3D scanning service takes an average of 10 minutes
        </h2>
        <p class="text-sm md:text-base text-gray-200 max-w-md">
            The 3D scanning service takes an average of 10 minutes, without complications or problems.
            We focus on making the job easy and well done
            Our service is for anyone who wants to immortalize a moment in their life and wants something beyond photos.
        </p>
        </div>

        <!-- Columna derecha: Redes sociales -->
        <div class="flex flex-wrap gap-4 md:justify-end">

        <!-- Instagram -->
        <a
            href="#"
            class="flex items-center gap-3 px-5 py-3
                bg-white/10 border border-white/20
                rounded-full backdrop-blur
                hover:bg-pink-500 hover:border-pink-500 transition"
        >
            <i class="fab fa-instagram text-lg"></i>
            <span class="text-sm font-medium">Instagram</span>
        </a>

        <!-- Facebook -->
        <a
            href="#"
            class="flex items-center gap-3 px-5 py-3
                bg-white/10 border border-white/20
                rounded-full backdrop-blur
                hover:bg-blue-600 hover:border-blue-600 transition"
        >
            <i class="fab fa-facebook-f text-lg"></i>
            <span class="text-sm font-medium">Facebook</span>
        </a>

        <!-- LinkedIn -->
        <a
            href="#"
            class="flex items-center gap-3 px-5 py-3
                bg-white/10 border border-white/20
                rounded-full backdrop-blur
                hover:bg-blue-700 hover:border-blue-700 transition"
        >
            <i class="fab fa-linkedin-in text-lg"></i>
            <span class="text-sm font-medium">LinkedIn</span>
        </a>

        </div>
    </div>
    </div>

</template>
