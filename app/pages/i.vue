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

    <section class="relative min-h-[36rem] bg-gradient-to-b from-[#EBC5AB] to-[#DDAE8E] px-4 pb-16 pt-8 sm:px-6 lg:min-h-[40rem] lg:pb-24 lg:pt-10">
      <div class="absolute left-[1%] -top-56 z-10 flex w-[98%] flex-wrap items-start justify-center gap-5 lg:justify-start lg:gap-12">
        <article v-for="(video, index) in videos" :key="video.id" class="w-full max-w-[210px] shrink-0 overflow-hidden rounded-2xl bg-white shadow-2xl">
          <video
            :src="video.videoUrl"
            controls
            playsinline
            preload="metadata"
            class="aspect-[9/16] w-full bg-black object-cover"
            :aria-label="video.title"
          />
          <button
            type="button"
            class="flex min-h-[58px] w-full items-center gap-2 border-t border-[#e6edf9] bg-gradient-to-b from-white to-[#f0f4fc] px-3 py-2 text-[#15294e] transition hover:brightness-[0.98] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#a94f37]"
            :class="getVideoProgress(video) === 4 ? 'progress-badge-complete border-[#f5bd32]' : ''"
            :aria-label="`${getVideoProgress(video)} / 4 ${copy.progress}`"
            @click="openGame(index)"
          >
            <span class="min-w-0 flex-1">
              <span class="mb-1 block text-center text-lg font-extrabold leading-none tracking-wide text-[#14284d]">{{ getVideoProgress(video) }} / 4</span>
              <span class="block h-2.5 overflow-hidden rounded-full bg-[#dce4f4] shadow-inner">
                <span class="block h-full rounded-full bg-emerald-500 transition-[width] duration-500 ease-out" :style="{ width: `${getVideoProgress(video) * 25}%` }" />
              </span>
            </span>
            <span
              class="progress-star grid size-10 shrink-0 place-items-center rounded-full border-2 text-[25px] leading-none transition-all duration-500"
              :class="getVideoProgress(video) === 4 ? 'progress-star-complete border-[#ffc329] bg-gradient-to-br from-[#fff5b2] via-[#ffc72e] to-[#f49a00] text-white' : 'border-[#bdc9df] bg-[#f7f9fd] text-[#9ba8c0]'"
              aria-hidden="true"
            >★</span>
          </button>
        </article>
      </div>
    </section>

    <Teleport to="body">
      <div v-if="gameOpen" class="fixed inset-0 z-[100] overflow-y-auto bg-[#17110f]/75 p-3 backdrop-blur-sm sm:p-6" @click.self="closeGame">
        <section class="mx-auto my-2 w-full max-w-[1440px] overflow-hidden rounded-3xl bg-[#f8eee7] shadow-2xl sm:my-6" role="dialog" aria-modal="true" :aria-label="copy.practice">
          <header class="flex items-center justify-between gap-4 bg-[#382a27] px-5 py-4 text-white sm:px-7">
            <div class="min-w-0">
              <h2 class="mt-1 truncate text-lg font-bold sm:text-xl">{{ gameName }}</h2>
            </div>
            <button type="button" class="grid size-10 shrink-0 place-items-center rounded-full bg-white/10 text-2xl leading-none hover:bg-white/20" :aria-label="isGeorgian ? 'დახურვა' : copy.close" @click="closeGame">×</button>
          </header>

          <div class="grid items-start gap-4 p-3 sm:p-5 xl:grid-cols-[minmax(0,1.15fr)_minmax(360px,0.85fr)]">
            <section class="overflow-hidden rounded-2xl bg-[#382a27] shadow-lg">
              <p class="px-4 py-3 text-sm font-semibold text-white">{{ copy.watch }} · {{ gameName }}</p>
              <video :key="activeVideo.id" :src="activeVideo.videoUrl" controls autoplay playsinline preload="metadata" class="aspect-video w-full bg-black object-contain" :aria-label="activeVideo.title" />
            </section>

            <section class="rounded-2xl bg-white p-4 shadow-lg sm:p-5 xl:min-h-[512px]" aria-live="polite">
              <div class="flex items-start justify-between gap-4">
                <div>
                  <p class="text-xs font-bold uppercase tracking-[0.16em] text-[#a25339]">{{ copy.matchWords }}</p>
                  <h3 class="mt-1 text-xl font-extrabold text-[#432d29]">{{ activeVideo.exerciseTitle || copy.matchWords }}</h3>
                </div>
                <div class="shrink-0 rounded-2xl bg-[#fbf2ec] px-3 py-2 text-center">
                  <span class="block text-[10px] font-bold uppercase tracking-wider text-[#98796d]">{{ copy.score }}</span>
                  <span class="text-lg font-extrabold text-[#432d29]">{{ score }}</span>
                </div>
              </div>
              <div class="mt-4">
                <div class="mb-2 flex items-center justify-between text-xs font-semibold text-[#775d52]"><span>{{ copy.progress }}</span><span>{{ correctCount }} / {{ pairs.length }}</span></div>
                <div class="h-2 overflow-hidden rounded-full bg-[#f0e5df]"><div class="h-full rounded-full bg-emerald-500 transition-all duration-300" :style="{ width: `${progress}%` }" /></div>
              </div>
              <p v-if="!complete" class="mt-4 text-sm text-[#775d52]">{{ copy.instructions }}</p>
              <div v-if="complete" class="mt-4 overflow-hidden rounded-2xl" aria-live="assertive">
                <img
                  :src="isGeorgian ? '/images/puppy-victory.png' : '/images/puppy-victory-es.png'"
                  :alt="isGeorgian ? 'ყოჩაღ! ყველა სიტყვა სწორად გამოიცანი!' : '¡Excelente! ¡Has acertado todas las palabras!'"
                  class="victory-art mx-auto h-auto w-full max-w-[620px] object-contain"
                />
              </div>
              <div v-if="!complete" class="mt-3 grid grid-cols-2 gap-3 sm:gap-4">
                <div>
                  <h4 class="mb-2 text-xs font-bold uppercase tracking-wider text-[#9a523a]">Español</h4>
                  <div class="space-y-2">
                    <button v-for="pair in pairs" :key="`es-${pair.id}`" type="button" :disabled="matched.has(pair.id)" class="flex min-h-11 w-full items-center justify-between gap-2 rounded-xl border px-3 py-2 text-left text-sm font-bold transition disabled:cursor-default" :class="wordClass('es', pair.id)" @click="chooseSpanish(pair.id)">
                      <span>{{ pair.spanish }}</span><span v-if="matched.has(pair.id)" aria-hidden="true">✓</span><span v-else-if="wrongSpanish === pair.id" aria-hidden="true">✕</span>
                    </button>
                  </div>
                </div>
                <div>
                  <h4 class="mb-2 text-xs font-bold uppercase tracking-wider text-[#9a523a]">ქართული</h4>
                  <div class="space-y-2">
                    <button v-for="pair in shuffledPairs" :key="`ge-${pair.id}`" type="button" :disabled="matched.has(pair.id)" class="flex min-h-11 w-full items-center justify-between gap-2 rounded-xl border px-3 py-2 text-left text-sm font-bold transition disabled:cursor-default" :class="wordClass('ge', pair.id)" @click="chooseGeorgian(pair.id)">
                      <span>{{ pair.georgian }}</span><span v-if="matched.has(pair.id)" aria-hidden="true">✓</span><span v-else-if="wrongGeorgian === pair.id" aria-hidden="true">✕</span>
                    </button>
                  </div>
                </div>
              </div>
              <p v-if="!complete" class="mt-4 min-h-5 text-xs font-medium text-[#94776b]">{{ feedback }}</p>
            </section>
          </div>
        </section>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
interface WordPair {
  id: string
  spanish: string
  georgian: string
}

interface VideoExercise {
  id: string
  title: string
  videoUrl: string
  exerciseTitle: string
  words: WordPair[]
}

definePageMeta({ layout: 'default', headerSolid: true })

const { locale } = useI18n()
const isGeorgian = computed(() => locale.value === 'ge')
const copy = computed(() => isGeorgian.value
  ? {
      kicker: 'უყურე • ისწავლე • ივარჯიშე', title: 'ესპანური ვიდეოებით', subtitle: 'უყურე ვიდეოს და დაუკავშირე ესპანური სიტყვები სწორ ქართულ თარგმანებს.',
      videoLabel: 'ვიდეო', watch: 'უყურე ვიდეოს', chooseVideo: 'აირჩიე ვიდეო', practice: 'სიტყვების თამაში', matchWords: 'დააკავშირე სიტყვები',
      score: 'ქულა', progress: 'პროგრესი', complete: 'შესანიშნავია! ყველა სიტყვა სწორად დააკავშირე.',
      instructions: 'აირჩიე ესპანური სიტყვა, შემდეგ კი მისი ქართული თარგმანი.', next: 'შემდეგი', correct: 'სწორია! სცადე შემდეგი წყვილი.',
      incorrect: 'ჯერ არა — სცადე კიდევ ერთხელ.',
    }
  : {
      kicker: 'MIRA • APRENDE • PRACTICA', title: 'Aprende español con vídeo', subtitle: 'Mira el vídeo y relaciona cada palabra en español con su traducción al georgiano.',
      videoLabel: 'Vídeo', watch: 'Mira el vídeo', chooseVideo: 'Elige un vídeo', practice: 'Juego de vocabulario', matchWords: 'Une las palabras', play: 'Play', close: 'Close game',
      score: 'Puntos', progress: 'Progreso', complete: '¡Muy bien! Has encontrado todas las parejas.',
      instructions: 'Elige una palabra en español y después su traducción al georgiano.', correct: '¡Correcto! Busca otra pareja.',
      incorrect: 'Aún no. Prueba otra vez.',
    })

const defaultVideos: VideoExercise[] = [
  {
    id: 'iberia-video-1', title: 'პატარა თამაში', videoUrl: 'https://res.cloudinary.com/dj6draudd/video/upload/v1794687352/Whats_App_Video_2026_11_06_at_18_05_53_a607db85ee.mp4', exerciseTitle: '',
    words: [{ id: 'grande', spanish: 'Grande', georgian: 'დიდი' }, { id: 'pequeno', spanish: 'Pequeño', georgian: 'პატარა' }, { id: 'lento', spanish: 'Lento', georgian: 'ნელი' }, { id: 'rapido', spanish: 'Rápido', georgian: 'ჩქარი' }],
  },
  {
    id: 'iberia-video-2', title: 'Descubre Georgia', videoUrl: 'https://res.cloudinary.com/dj6draudd/video/upload/v1794687335/Whats_App_Video_2026_11_11_at_18_09_15_de49856e31.mp4', exerciseTitle: '',
    words: [{ id: 'fuera', spanish: 'Fuera', georgian: 'გარეთ' }, { id: 'dentro', spanish: 'Dentro', georgian: 'შიგნით' }, { id: 'caja', spanish: 'Caja', georgian: 'ყუთი' }, { id: 'pelota', spanish: 'Pelota', georgian: 'ბურთი' }],
  },
  {
    id: 'iberia-video-3', title: 'Historias de Georgia', videoUrl: 'https://res.cloudinary.com/dj6draudd/video/upload/v1795814302/Whats_App_Video_2026_11_25_at_21_21_25_f3b3c44514.mp4', exerciseTitle: '',
    words: [{ id: 'gustan', spanish: 'Gustan', georgian: 'მომწონს' }, { id: 'pescado', spanish: 'Pescado', georgian: 'თევზი' }, { id: 'no-me-gusta', spanish: 'No me gusta', georgian: 'არ მომწონს' }, { id: 'cafe', spanish: 'Café', georgian: 'ყავა' }],
  },
]

const videos = ref<VideoExercise[]>(defaultVideos)
const activeVideoIndex = ref(0)
const gameOpen = ref(false)
const activeVideo = computed(() => videos.value[activeVideoIndex.value] ?? defaultVideos[0]!)
const gameName = computed(() => isGeorgian.value ? 'პატარა თამაში' : 'Pequeño juego')
const { user } = useAuth()
const progressByVideo = ref<Record<string, { matchedIds: string[], score: number }>>({})
const progressStorageKey = computed(() => `iberia-video-progress:${user.value?.id ? `user-${user.value.id}` : 'guest'}`)
const pairs = computed(() => activeVideo.value.words.slice(0, 4))
const shuffledPairs = ref<WordPair[]>([])
const selectedSpanish = ref<string | null>(null)
const matched = ref(new Set<string>())
const wrongSpanish = ref<string | null>(null)
const wrongGeorgian = ref<string | null>(null)
const score = ref(0)
const feedback = ref('')
const correctCount = computed(() => matched.value.size)
const progress = computed(() => pairs.value.length ? correctCount.value / pairs.value.length * 100 : 0)
const complete = computed(() => pairs.value.length > 0 && correctCount.value === pairs.value.length)

function shuffleWords(words: WordPair[]) {
  const shuffled = [...words]
  for (let index = shuffled.length - 1; index > 0; index--) {
    const swap = Math.floor(Math.random() * (index + 1))
    ;[shuffled[index], shuffled[swap]] = [shuffled[swap]!, shuffled[index]!]
  }
  return shuffled
}

function resetExercise() {
  shuffledPairs.value = shuffleWords(pairs.value)
  selectedSpanish.value = null
  matched.value = new Set()
  wrongSpanish.value = null
  wrongGeorgian.value = null
  feedback.value = ''
}

function getVideoProgress(video: VideoExercise) {
  const savedIds = progressByVideo.value[video.id]?.matchedIds ?? []
  const validIds = new Set(video.words.map(word => word.id))
  return Math.min(4, savedIds.filter(id => validIds.has(id)).length)
}

function loadSavedProgress() {
  if (!import.meta.client) return
  try {
    const saved = localStorage.getItem(progressStorageKey.value)
    progressByVideo.value = saved ? JSON.parse(saved) as Record<string, { matchedIds: string[], score: number }> : {}
  } catch {
    progressByVideo.value = {}
  }
  if (gameOpen.value) restoreActiveProgress()
}

function restoreActiveProgress() {
  const saved = progressByVideo.value[activeVideo.value.id]
  const validIds = new Set(pairs.value.map(pair => pair.id))
  matched.value = new Set((saved?.matchedIds ?? []).filter(id => validIds.has(id)))
  score.value = saved?.score ?? matched.value.size * 10
}

function saveActiveProgress() {
  progressByVideo.value = {
    ...progressByVideo.value,
    [activeVideo.value.id]: { matchedIds: [...matched.value], score: score.value },
  }
  if (import.meta.client) {
    try {
      localStorage.setItem(progressStorageKey.value, JSON.stringify(progressByVideo.value))
    } catch {
      // The active game still works if browser storage is unavailable.
    }
  }
}

watch(() => user.value?.id, loadSavedProgress, { immediate: true })

function openGame(index: number) {
  activeVideoIndex.value = index
  resetExercise()
  restoreActiveProgress()
  gameOpen.value = true
}

function closeGame() {
  gameOpen.value = false
}

function chooseSpanish(id: string) {
  if (matched.value.has(id)) return
  selectedSpanish.value = id
  wrongSpanish.value = null
  wrongGeorgian.value = null
  feedback.value = ''
}

function chooseGeorgian(id: string) {
  if (!selectedSpanish.value || matched.value.has(id)) return
  if (selectedSpanish.value === id) {
    matched.value = new Set([...matched.value, id])
    score.value += 10
    saveActiveProgress()
    feedback.value = copy.value.correct
    selectedSpanish.value = null
    wrongSpanish.value = null
    wrongGeorgian.value = null
    return
  }
  score.value = Math.max(0, score.value - 1)
  saveActiveProgress()
  wrongSpanish.value = selectedSpanish.value
  wrongGeorgian.value = id
  feedback.value = copy.value.incorrect
  selectedSpanish.value = null
  window.setTimeout(() => {
    wrongSpanish.value = null
    wrongGeorgian.value = null
  }, 900)
}

function wordClass(side: 'es' | 'ge', id: string) {
  if (matched.value.has(id)) return 'border-emerald-300 bg-emerald-50 text-emerald-800'
  if ((side === 'es' && wrongSpanish.value === id) || (side === 'ge' && wrongGeorgian.value === id)) return 'border-red-300 bg-red-50 text-red-700'
  if (side === 'es' && selectedSpanish.value === id) return 'border-[#b76345] bg-[#fff4ed] text-[#783e2d] ring-2 ring-[#b76345]/20'
  return 'border-[#eaded7] bg-[#fffdfb] text-[#49352e] hover:border-[#c98b70] hover:bg-[#fff7f2]'
}

onMounted(async () => {
  try {
    const response = await $fetch<{ data?: Array<Record<string, unknown>> }>('/api/strapi/video-exercises?filters[isActive][$eq]=true&pagination[pageSize]=100&sort=order:asc')
    const records = response.data ?? []
    const cmsVideos = records.map((record, index): VideoExercise => {
      const attrs = (record.attributes ?? record) as Record<string, unknown>
      const rawWords = attrs.words
      let words: WordPair[] = []
      if (Array.isArray(rawWords)) {
        words = rawWords.map((word, wordIndex) => {
          const item = word as Record<string, unknown>
          return { id: String(item.id ?? `${index}-${wordIndex}`), spanish: String(item.spanish ?? ''), georgian: String(item.georgian ?? '') }
        }).filter(word => word.spanish && word.georgian)
      } else if (typeof rawWords === 'string') {
        try { words = JSON.parse(rawWords) as WordPair[] } catch { words = [] }
      }
      return {
        id: String(attrs.videoId ?? record.documentId ?? record.id ?? `cms-${index}`),
        title: String(attrs.title ?? `Vídeo ${index + 1}`),
        videoUrl: String(attrs.videoUrl ?? ''),
        exerciseTitle: String(attrs.exerciseTitle ?? ''),
        words: words.slice(0, 4),
      }
    }).filter(video => video.videoUrl && video.words.length === 4)
    if (cmsVideos.length) videos.value = cmsVideos
  } catch {
    // Keep the built-in exercises available if the CMS is temporarily unavailable.
  }
  resetExercise()
  restoreActiveProgress()
})

const url = useRequestURL()
useSeoMeta({
  title: 'I - Iberia',
  description: 'Aprende español con vídeos y juegos de vocabulario español-georgiano.',
  ogTitle: 'I - Iberia',
  ogDescription: 'Aprende español con vídeos y juegos de vocabulario español-georgiano.',
  ogUrl: url.href,
  ogType: 'website',
  twitterTitle: 'I - Iberia',
  twitterDescription: 'Aprende español con vídeos y juegos de vocabulario español-georgiano.',
})
useHead({ link: [{ rel: 'canonical', href: url.href }] })
</script>

<style scoped>
.progress-badge-complete {
  box-shadow: 0 0 15px rgb(255 194 43 / 42%), inset 0 0 0 1px rgb(255 255 255 / 90%);
}

.progress-star-complete {
  animation: star-glow 1.8s ease-in-out infinite alternate;
  text-shadow: 0 1px 2px rgb(150 77 0 / 45%);
}

@keyframes star-glow {
  from { box-shadow: 0 0 5px rgb(255 196 42 / 40%); transform: scale(1); }
  to { box-shadow: 0 0 16px rgb(255 196 42 / 80%); transform: scale(1.05); }
}

.victory-art {
  animation: victory-pop 700ms cubic-bezier(0.2, 0.9, 0.25, 1.2) both;
}

@keyframes victory-pop {
  from { opacity: 0; transform: scale(0.82) translateY(12px); }
  to { opacity: 1; transform: scale(1) translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .victory-art { animation: none; }
  .progress-star-complete { animation: none; }
}
</style>
