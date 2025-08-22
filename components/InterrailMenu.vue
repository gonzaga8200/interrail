<template>
  <nav class="w-full bg-gray-800 text-white p-3 shadow-lg">
    <ul class="flex justify-center space-x-4">
      <li>
        <NuxtLink to="/" class="px-4 py-2 rounded-md font-semibold hover:bg-gray-700 transition-colors duration-200">
          Mapa de Viaje
        </NuxtLink>
      </li>
      <li>
        <NuxtLink to="/ciudades" class="px-4 py-2 rounded-md font-semibold hover:bg-gray-700 transition-colors duration-200">
          Lista de Ciudades
        </NuxtLink>
      </li>
    </ul>
  </nav>
</template>

<script setup>
// This is a presentation component, no script logic is needed.
</script>
