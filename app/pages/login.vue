<template>
  <div class="login-scene relative isolate flex min-h-screen items-center justify-center overflow-hidden px-4 py-8 sm:px-8 lg:py-12">
    <video
      class="scene-art"
      src="https://res.cloudinary.com/dj6draudd/video/upload/v1797862928/Iberia_Second_Video_Full_HD_8_60fb5c202c.mp4"
      autoplay muted loop playsinline aria-hidden="true" tabindex="-1"
    />
    <div class="scene-shade" aria-hidden="true" />
    <div class="drifting-leaves" aria-hidden="true">
      <span class="leaf leaf-one" />
      <span class="leaf leaf-two" />
      <span class="leaf leaf-three" />
      <span class="leaf leaf-four" />
      <span class="leaf leaf-five" />
      <span class="leaf leaf-six" />
      <span class="leaf leaf-seven" />
      <span class="leaf leaf-eight" />
    </div>

    <div class="login-layout relative z-10 w-full max-w-6xl">
      <div class="auth-card w-full p-6 sm:p-8">
      <div class="mb-7 text-center">
        <NuxtLink :to="localePath('/')" class="mb-5 inline-flex items-center justify-center">
          <img
            src="https://res.cloudinary.com/dj6draudd/image/upload/v1771671543/logo_iberia_icon_b2924031c3.svg"
            alt="Iberia"
            width="40"
            height="40"
            class="size-9"
          />
        </NuxtLink>
        <h1 class="font-display text-2xl font-bold text-[#f7ead0]">{{ $t('auth.loginTitle') }}</h1>
        <p class="mt-2 text-sm text-[#c5c6c4]">{{ $t('auth.loginSubtitle') }}</p>
      </div>

      <form class="space-y-4" @submit.prevent="handleLogin">
        <div v-if="error" class="rounded border border-red-100 bg-red-50 px-4 py-3 text-sm text-red-600">
          {{ error }}
        </div>

        <div>
            <label class="mb-1.5 block text-sm font-medium text-[#eee6d8]">{{ $t('auth.email') }}</label>
          <input
            v-model="form.email"
            type="email"
            required
            autocomplete="email"
            class="login-input"
            :placeholder="$t('auth.emailPlaceholder')"
          />
        </div>

        <div>
          <div class="mb-1.5 flex items-center justify-between gap-4">
            <label class="text-sm font-medium text-[#eee6d8]">{{ $t('auth.password') }}</label>
            <NuxtLink
              :to="localePath('/forgot-password')"
              class="text-xs text-[#e2b85b] hover:underline"
            >
              {{ $t('auth.forgotPasswordLink') }}
            </NuxtLink>
          </div>
          <input
            v-model="form.password"
            type="password"
            required
            autocomplete="current-password"
            class="login-input"
            :placeholder="$t('auth.passwordPlaceholder')"
          />
        </div>

        <button
          type="submit"
          :disabled="loading"
          class="flex w-full items-center justify-center gap-2 rounded bg-[#bd8732] px-4 py-2.5 text-sm font-semibold text-[#171b22] transition-colors hover:bg-[#d09a42] disabled:cursor-not-allowed disabled:opacity-60"
        >
          <svg v-if="loading" class="size-4 animate-spin" viewBox="0 0 24 24" fill="none">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"/>
          </svg>
          {{ $t('auth.login') }}
        </button>
      </form>

      <div class="relative my-5">
        <div class="absolute inset-0 flex items-center">
          <div class="w-full border-t border-[#4e5661]" />
        </div>
        <div class="relative flex justify-center">
          <span class="rounded bg-[#202832] px-3 text-xs text-[#c5c6c4]">{{ $t('auth.orContinueWith') }}</span>
        </div>
      </div>

      <button
        type="button"
        class="flex w-full items-center justify-center gap-3 rounded border border-[#c8b17d] bg-[#f7f3eb] px-4 py-2.5 text-sm font-medium text-[#27313c] transition-colors hover:bg-white"
        @click="connectWithProvider('google')"
      >
        <svg class="size-4" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
          <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/>
          <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/>
          <path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l3.66-2.84z" fill="#FBBC05"/>
          <path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" fill="#EA4335"/>
        </svg>
        {{ $t('auth.continueWithGoogle') }}
      </button>

      <p class="mt-6 text-center text-sm text-[#c5c6c4]">
        {{ $t('auth.noAccount') }}
        <NuxtLink :to="localePath('/register')" class="font-medium text-[#e2b85b] hover:underline">
          {{ $t('auth.createAccount') }}
        </NuxtLink>
      </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
definePageMeta({ layout: 'default', headerSolid: true, hideFooter: true })

const { t } = useI18n()
const localePath = useLocalePath()
const router = useRouter()
const { login, token, connectWithProvider } = useAuth()

if (token.value) {
  await navigateTo(localePath('/account'))
}

const form = reactive({ email: '', password: '' })
const loading = ref(false)
const error = ref('')

async function handleLogin() {
  loading.value = true
  error.value = ''
  try {
    await login(form.email, form.password)
    await router.push(localePath('/account'))
  }
  catch (err: unknown) {
    const e = err as { data?: { error?: { message?: string } } }
    error.value = e?.data?.error?.message ?? t('auth.errorGeneric')
  }
  finally {
    loading.value = false
  }
}
</script>

<style scoped>
.login-scene {
  background: #171815;
}

.login-layout {
  display: flex;
  justify-content: flex-end;
}

.scene-art {
  position: absolute;
  inset: 0;
  z-index: -2;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center top;
}

.scene-shade {
  position: absolute;
  inset: 0;
  z-index: -1;
  background: linear-gradient(90deg, rgb(15 20 17 / 0.12), rgb(15 20 17 / 0.28) 48%, rgb(15 20 17 / 0.5));
}

.auth-card {
  box-sizing: border-box;
  max-width: 430px;
  border: 1px solid rgb(207 171 99 / 0.58);
  border-radius: 18px;
  background: rgb(22 29 39 / 0.92);
  box-shadow: 0 24px 60px rgb(0 0 0 / 0.4);
  backdrop-filter: blur(16px);
}

.login-input {
  box-sizing: border-box;
  width: 100%;
  border: 1px solid #5c6670;
  border-radius: 4px;
  background: #f5f1e9;
  padding: 0.625rem 0.75rem;
  color: #202a35;
  font-size: 0.875rem;
  outline: none;
  transition: border-color 150ms ease, box-shadow 150ms ease;
}

.login-input::placeholder {
  color: #827d73;
}

.login-input:focus {
  border-color: #c99a45;
  box-shadow: 0 0 0 3px rgb(201 154 69 / 0.2);
}

.drifting-leaves {
  position: absolute;
  inset: 0;
  z-index: 20;
  overflow: hidden;
  pointer-events: none;
}

.leaf {
  position: absolute;
  top: -7%;
  width: clamp(0.55rem, 1vw, 0.85rem);
  height: clamp(0.85rem, 1.5vw, 1.2rem);
  border-radius: 90% 0 90% 0;
  background: #fff7b2;
  filter: drop-shadow(0 2px 1px rgb(44 83 34 / 0.18));
  animation: leaf-fall linear infinite;
}

.leaf-one { left: 9%; animation-duration: 11s; animation-delay: -3s; }
.leaf-two { left: 23%; background: #ffffff; animation-duration: 13s; animation-delay: -9s; }
.leaf-three { left: 39%; background: #fff0a1; animation-duration: 12s; animation-delay: -6s; }
.leaf-four { left: 52%; background: #f6d66a; animation-duration: 10s; animation-delay: -2s; }
.leaf-five { left: 65%; background: #ffffff; animation-duration: 14s; animation-delay: -11s; }
.leaf-six { left: 75%; background: #fff7b2; animation-duration: 12.5s; animation-delay: -5s; }
.leaf-seven { left: 87%; background: #f6d66a; animation-duration: 10.5s; animation-delay: -8s; }
.leaf-eight { left: 95%; background: #ffffff; animation-duration: 13.5s; animation-delay: -4s; }

@keyframes leaf-fall {
  0% {
    transform: translate3d(0, -5vh, 0) rotate(0deg);
    opacity: 0;
  }
  12% {
    opacity: 0.95;
  }
  44% {
    transform: translate3d(2.4rem, 44vh, 0) rotate(180deg);
  }
  100% {
    transform: translate3d(-1.6rem, 110vh, 0) rotate(410deg);
    opacity: 0;
  }
}

@media (max-width: 639px) {
  .login-scene {
    padding: 1rem;
  }

  .auth-card {
    padding: 1.5rem;
  }
}

@media (min-width: 640px) and (max-width: 1023px) {
  .login-layout {
    justify-content: center;
  }
}

@media (prefers-reduced-motion: reduce) {
  .leaf,
  .scene-art {
    animation: none;
  }

  .leaf {
    display: none;
  }

}
</style>
