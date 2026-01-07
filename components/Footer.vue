<script setup>
  import { useRoute } from 'vue-router'

  const route = useRoute()
</script>
<template>
  
  <footer class="w-full px-6 py-6 text-center text-sm text-gray-600 border-t border-gray-200">
    © {{ new Date().getFullYear() }} 3Druleswa All Rights Reserved.
  </footer>

</template>
