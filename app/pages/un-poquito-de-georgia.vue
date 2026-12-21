<template>
  <main class="georgia-gallery" @click="closeVideo">
    <div class="gallery-wash" aria-hidden="true" />
    <section class="gallery-content mx-auto max-w-[1600px] px-4 pb-14 pt-20 sm:px-7 lg:px-10 lg:pb-20 lg:pt-24">
      <div class="gallery-intro-spacer" aria-hidden="true" />

      <section class="w-full" :aria-label="isSpanish ? 'Galería de vídeos' : 'ვიდეოების გალერეა'">
        <article
          v-for="video in filteredVideos"
          :key="video.src"
          class="video-card relative overflow-hidden bg-transparent transition-[width] duration-300"
          :style="{ width: '100%', maxWidth: selectedVideo?.src === video.src ? '460px' : '24rem' }"
          @click.stop
        >
          <div v-if="selectedVideo?.src === video.src" class="relative flex items-center justify-center bg-zinc-950" :style="{ height: 'min(480px, 60vh)' }">
            <video
              :key="selectedVideo.src"
              :src="selectedVideo.src"
              :poster="selectedVideo.poster"
              controls
              autoplay
              playsinline
              class="size-full object-contain"
            />
            <button
              type="button"
              class="absolute right-2 top-2 flex size-9 items-center justify-center rounded-full bg-black/70 text-xl text-white hover:bg-black/90"
              :aria-label="isSpanish ? 'Cerrar vídeo ampliado' : 'გადიდებული ვიდეოს დახურვა'"
              @click="closeVideo"
            >
              ×
            </button>
          </div>
          <button
            v-else
            type="button"
            class="group relative block aspect-video w-full overflow-hidden bg-zinc-950 text-white"
            :aria-label="isSpanish ? 'Ampliar vídeo' : 'ვიდეოს გადიდება'"
            @click="openVideo(video)"
          >
            <img :src="video.poster" alt="" class="size-full object-cover transition-transform duration-300 group-hover:scale-[1.03]" />
            <span class="absolute inset-0 flex items-center justify-center bg-black/10 transition-colors group-hover:bg-black/25">
              <span class="flex size-14 items-center justify-center rounded-full border border-white/80 bg-black/55 shadow-lg">
                <svg class="ml-1 size-6" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M8 5.2c-.7-.4-1.5.1-1.5.9v11.8c0 .8.8 1.3 1.5.9l10-5.9a1 1 0 0 0 0-1.8L8 5.2Z" /></svg>
              </span>
            </span>
          </button>
        </article>
      </section>

    </section>

  </main>
</template>

<script setup lang="ts">
definePageMeta({ layout: 'default', headerSolid: true })

const { locale } = useI18n()
const isSpanish = computed(() => locale.value === 'es')
const selectedVideo = ref<{ src: string, poster: string, title: string } | null>(null)

function openVideo(video: { src: string, poster: string, title: string }) {
  selectedVideo.value = video
}

function closeVideo() {
  selectedVideo.value = null
}

const videos = computed(() => {
  const media = [
    {
      src: 'https://res.cloudinary.com/dj6draudd/video/upload/v1797866107/Iberia_Te_Espero_Logo_Izquierda_f6daf772bc.mov',
      poster: 'https://res.cloudinary.com/dj6draudd/video/upload/so_1/v1797866107/Iberia_Te_Espero_Logo_Izquierda_f6daf772bc.jpg',
      es: 'Iberia — te espero',
      ge: 'იბერია — გელოდები',
    },
  ]
  return media.map(video => ({ ...video, title: isSpanish.value ? video.es : video.ge }))
})

const filteredVideos = computed(() => videos.value)
</script>

<style scoped>
.georgia-gallery {
  position: relative;
  min-height: calc(100vh - 4rem);
  background-color: #e8e4d7;
  background-image: url('https://res.cloudinary.com/dj6draudd/image/upload/v1797865605/Georgian_Mountain_Valley_Panorama_4b15e8dd8c.png');
  background-position: center top;
  background-size: cover;
  background-attachment: fixed;
}

.gallery-wash {
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgb(255 255 255 / 0.16), rgb(255 251 232 / 0.43) 60%, rgb(240 245 223 / 0.32));
  pointer-events: none;
}

.gallery-content {
  position: relative;
  z-index: 1;
}

.gallery-intro-spacer {
  height: 280px;
}

@media (max-width: 639px) {
  .gallery-intro-spacer {
    height: 250px;
  }
}

.video-card video {
  background: #111;
}

@media (max-width: 767px) {
  .georgia-gallery {
    background-attachment: scroll;
    background-position: center top;
  }
}
</style>
