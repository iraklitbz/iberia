<template>
  <div>
    <section class="relative min-h-[520px] overflow-hidden bg-[linear-gradient(to_bottom,#6A4037_0%,#6A4037_54%,#EBC5AB_54%,#EBC5AB_100%)] pt-16 lg:min-h-[760px] lg:pt-[70px]">
      <img
        src="https://res.cloudinary.com/dj6draudd/image/upload/v1794687104/Gemini_Generated_Image_7mtdvl7mtdvl7mtd_120b0bd9b1.jpg"
        alt=""
        aria-hidden="true"
        class="absolute inset-0 h-full w-full object-contain object-top"
      />

    </section>

    <section class="relative min-h-[28rem] bg-gradient-to-b from-[#EBC5AB] to-[#DDAE8E] py-16">
      <div class="absolute left-[5%] -top-28 z-10 flex w-[90vw] max-w-[600px] gap-3 sm:w-[70vw] lg:-top-48 lg:w-[30vw]">
        <video
          src="https://res.cloudinary.com/dj6draudd/video/upload/v1794687352/Whats_App_Video_2026_11_06_at_18_05_53_a607db85ee.mp4"
          controls
          playsinline
          preload="metadata"
          class="aspect-[9/16] min-w-0 flex-1 rounded-xl object-cover shadow-xl"
          aria-label="Video 1 de Iberia"
        />
        <video
          src="https://res.cloudinary.com/dj6draudd/video/upload/v1794687335/Whats_App_Video_2026_11_11_at_18_09_15_de49856e31.mp4"
          controls
          playsinline
          preload="metadata"
          class="aspect-[9/16] min-w-0 flex-1 rounded-xl object-cover shadow-xl"
          aria-label="Video 2 de Iberia"
        />
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ layout: 'default', headerSolid: true })

const url = useRequestURL()

useSeoMeta({
  title: 'I - Iberia',
  description: 'I',
  ogTitle: 'I',
  ogDescription: 'I',
  ogUrl: url.href,
  ogType: 'website',
  twitterTitle: 'I',
  twitterDescription: 'I',
})

useHead({ link: [{ rel: 'canonical', href: url.href }] })
</script>
