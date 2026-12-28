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
              width="22"
              height="22"
              viewBox="0 0 64 64"
              fill="none"
              aria-hidden="true"
            >
              <path
                d="M32 8L52 19.5V44.5L32 56L12 44.5V19.5L32 8Z"
                fill="var(--sc-card)"
                stroke="var(--sc-primary)"
                stroke-width="3.5"
                stroke-linejoin="round"
              />
              <rect
                x="20"
                y="25"
                width="24"
                height="16"
                rx="3"
                stroke="var(--sc-text)"
                stroke-width="3"
              />
              <path
                d="M21 26.5L32 34L43 26.5"
                stroke="var(--sc-primary)"
                stroke-width="3"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <rect
                x="27"
                y="18"
                width="10"
                height="7"
                rx="2"
                fill="var(--sc-primary)"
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
