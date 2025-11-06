<template>
  <div class="min-h-screen bg-gray-950 text-gray-100">
    <Header />
    <main>
      <slot />
    </main>
  </div>
</template>

<script setup lang="ts">
useHead({
  script: [
    {
      async: true,
      src: "https://www.googletagmanager.com/gtag/js?id=G-NH40R054CN",
    },
    {
      innerHTML: `
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'G-NH40R054CN');
      `,
      type: "text/javascript",
    },
  ],
  _dangerouslyDisableSanitizersByTagID: {
    gtag: ["innerHTML"],
  },
});

</script>