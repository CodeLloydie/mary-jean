<template>
  <div class="font-mono min-h-screen bg-page text-ink">
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>

<script setup lang="ts">
useHead({
  link: [
    { rel: 'icon', type: 'image/svg+xml', href: '/favicon.svg' },
    { rel: 'icon', type: 'image/x-icon',  href: '/favicon.ico' },
  ],
})
</script>
