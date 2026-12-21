<template>
  <div class="flex min-h-screen flex-col bg-white font-sans text-zinc-800">
    <AppHeader />
    <main class="flex-1">
      <slot />
    </main>
    <AppFooter v-if="!route.meta.hideFooter" />
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
</script>
