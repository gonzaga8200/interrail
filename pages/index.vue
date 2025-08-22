<template>
  <div class="flex flex-col h-screen w-screen">
    <InterrailMenu />

    <ClientOnly>
      <MapaInterrail class="flex-grow" />
    </ClientOnly>
  </div>
</template>

<script setup>
import MapaInterrail from '../components/MapaInterrail.vue';
import InterrailMenu from '../components/InterrailMenu.vue';
</script>

<style>
/* Global styles to ensure proper layout */
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
  width: 100%;
}
</style>
