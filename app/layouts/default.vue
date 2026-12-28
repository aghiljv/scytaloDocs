<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

const route = useRoute()
const theme = ref<'dark' | 'light'>('dark')

onMounted(() => {
  const saved = window.localStorage.getItem('scytalo-theme')
  if (saved === 'light' || saved === 'dark') {
    theme.value = saved
  } else if (window.matchMedia('(prefers-color-scheme: light)').matches) {
    theme.value = 'light'
  }
  document.documentElement.dataset.theme = theme.value
})

function toggleTheme() {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
  document.documentElement.dataset.theme = theme.value
  window.localStorage.setItem('scytalo-theme', theme.value)
}

const navLinks = [
  { label: 'Docs', to: '/docs' },
  { label: 'Privacy', to: '/privacy' },
  { label: 'Child Safety', to: '/child-safety' }
]
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <header
      class="sticky top-0 z-30 border-b backdrop-blur-md"
      style="background-color: color-mix(in srgb, var(--sc-bg) 88%, transparent); border-color: var(--sc-border);"
    >
      <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
        <NuxtLink
          to="/"
          class="flex items-center gap-2.5 no-underline shrink-0"
          style="color: var(--sc-text);"
        >
          <span
            class="w-9 h-9 rounded-xl flex items-center justify-center border"
            style="background-color: var(--sc-primary-soft); border-color: var(--sc-border);"
          >
            <svg
              width="24"
              height="24"
              viewBox="20 20 68 68"
              fill="none"
              aria-hidden="true"
            >
              <path
                fill="var(--sc-text)"
                d="M54.0,22.0 L76.72,35.12 L68.06,40.12 L54.0,32.0 L34.95,43.0 L34.95,52.1 L38.5,54.15 L38.5,64.15 L26.29,57.1 L26.29,38.0 Z"
              />
              <path
                d="M54.0,84.61 L33.68,72.88 L39.94,69.27 L54.0,77.39 L74.26,65.7 L74.26,55.2 L70.7,53.14 L70.7,45.92 L80.51,51.6 L80.51,69.31 Z"
                stroke="var(--sc-primary)"
                stroke-linejoin="miter"
                stroke-miterlimit="6"
                stroke-width="2.4"
              />
              <path
                d="M49.5,46.6 L49.5,42.8 A4.5,4.5 0 0,1 58.5,42.8 L58.5,46.6"
                stroke="var(--sc-primary)"
                stroke-linecap="butt"
                stroke-width="2.8"
              />
              <path
                fill="var(--sc-primary)"
                d="M46.8,46.2 L61.2,46.2 L62.5,47.5 L62.5,50.4 L45.5,50.4 L45.5,47.5 Z"
              />
              <path
                fill="var(--sc-text)"
                d="M43.7,52.6 L64.3,52.6 L54.6,60.3 L53.4,60.3 Z"
              />
              <path
                fill="var(--sc-text)"
                d="M42.0,54.1 L50.2,60.5 L42.0,66.5 Z"
              />
              <path
                fill="var(--sc-text)"
                d="M66.0,54.1 L66.0,66.5 L57.8,60.5 Z"
              />
              <path
                fill="var(--sc-text)"
                d="M43.7,67.8 L51.6,61.7 L54.0,63.5 L56.4,61.7 L64.3,67.8 Z"
              />
            </svg>
          </span>
          <span class="font-bold text-lg tracking-tight">{{ SCYTALO_CONFIG.name }}</span>
        </NuxtLink>

        <nav
          class="flex items-center gap-1 sm:gap-2"
          aria-label="Primary"
        >
          <NuxtLink
            v-for="item in navLinks"
            :key="item.to"
            :to="item.to"
            class="px-2.5 sm:px-3 py-1.5 rounded-lg text-sm font-medium no-underline transition-colors"
            :style="
              route.path === item.to
                ? { backgroundColor: 'var(--sc-primary-soft)', color: 'var(--sc-primary)' }
                : { color: 'var(--sc-muted)' }
            "
          >
            {{ item.label }}
          </NuxtLink>
          <button
            type="button"
            class="ml-1 w-9 h-9 rounded-lg border flex items-center justify-center cursor-pointer transition-colors"
            style="background-color: var(--sc-card); border-color: var(--sc-border); color: var(--sc-muted);"
            :aria-label="theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'"
            :title="theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'"
            @click="toggleTheme"
          >
            <svg
              v-if="theme === 'dark'"
              width="17"
              height="17"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <circle
                cx="12"
                cy="12"
                r="4"
              />
              <path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41" />
            </svg>
            <svg
              v-else
              width="16"
              height="16"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z" />
            </svg>
          </button>
        </nav>
      </div>
    </header>

    <main class="flex-1 w-full max-w-5xl mx-auto px-4 sm:px-6 py-8 sm:py-12">
      <slot />
    </main>

    <footer
      class="border-t mt-12"
      style="border-color: var(--sc-border);"
    >
      <div
        class="max-w-5xl mx-auto px-4 sm:px-6 py-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 text-sm"
        style="color: var(--sc-muted);"
      >
        <div class="space-y-1">
          <div
            class="font-semibold"
            style="color: var(--sc-text);"
          >
            {{ SCYTALO_CONFIG.name }} &middot; Zero-Server Tor E2EE Messaging
          </div>
          <div
            class="text-xs"
            style="color: var(--sc-subtle);"
          >
            Package <span class="sc-code">{{ SCYTALO_CONFIG.packageId }}</span> &middot;
            Contact
            <a
              :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
              class="underline"
              style="color: var(--sc-primary);"
            >{{ SCYTALO_CONFIG.contactEmail }}</a>
          </div>
        </div>
        <div class="flex flex-wrap items-center gap-4 text-xs sm:text-sm">
          <NuxtLink
            to="/docs"
            class="hover:underline"
            style="color: var(--sc-muted);"
          >Docs</NuxtLink>
          <NuxtLink
            to="/privacy"
            class="hover:underline"
            style="color: var(--sc-muted);"
          >Privacy Policy</NuxtLink>
          <NuxtLink
            to="/child-safety"
            class="hover:underline"
            style="color: var(--sc-muted);"
          >Child Safety</NuxtLink>
          <a
            :href="SCYTALO_CONFIG.portfolioUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="hover:underline"
            style="color: var(--sc-muted);"
          >aghiljose.com</a>
        </div>
      </div>
    </footer>
  </div>
</template>
