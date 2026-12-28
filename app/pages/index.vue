<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

useHead({
  title: 'Scytalo — Zero-Server Tor E2EE Messaging'
})

const steps = [
  {
    number: '1',
    title: 'Create a local vault',
    description:
      'Set an optional local nickname, a vault password, and a 6-character Quick PIN. No email, phone number, or server signup.'
  },
  {
    number: '2',
    title: 'Exchange QR codes mutually',
    description:
      'Both you and your friend add each other\'s invite ID out-of-band. Strangers cannot discover you, message you, or check if you are online.'
  },
  {
    number: '3',
    title: 'Chat directly over Tor v3',
    description:
      'Messages, EXIF-stripped photos, videos, files, and voice notes stay encrypted locally and deliver peer-to-peer whenever both devices are online.'
  }
]

const tours = [
  {
    title: 'Mutual Contact Exchange',
    description:
      'Scan your friend\'s QR code or share your scytalo://v1/ invite token. Every alias you assign stays strictly on your own phone.',
    src: '/images/screenshots/add-contact.png',
    alt: 'Scytalo Mutual Contact Exchange screen showing QR code and invite token',
    caption: 'Share your QR code or paste a friend\'s ID'
  },
  {
    title: 'Encrypted Chats, Replies & Voice',
    description:
      'Send text, replies, photos, videos, files, and voice notes. Offline messages queue securely on device and send automatically when reconnected.',
    src: '/images/screenshots/chat.png',
    alt: 'Scytalo 1:1 end-to-end encrypted chat screen with reply quote and read ticks',
    caption: 'Direct Tor chat with reply quotes & read receipts'
  },
  {
    title: 'Screen Security, Vault Lock & Themes',
    description:
      'Blocks screenshots and shields chats in Recent Apps by default, supports auto-lock with password, Quick PIN, or optional Fingerprint Unlock, and offers 6 WCAG-contrast accent colours with matching app icons.',
    src: '/images/screenshots/settings.png',
    alt: 'Scytalo Privacy and Tor Settings screen showing themes, accent swatches, and vault security',
    caption: 'Screen security, vault lock, Tor status & accent themes'
  }
]
</script>

<template>
  <div class="space-y-16">
    <!-- Hero with real Home screenshot -->
    <section class="grid grid-cols-1 lg:grid-cols-12 items-center gap-10 pt-2 sm:pt-6">
      <div class="lg:col-span-7 space-y-6">
        <div
          class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-semibold border"
          style="background-color: var(--sc-success-soft); border-color: var(--sc-success); color: var(--sc-success);"
        >
          <span
            class="w-2 h-2 rounded-full"
            style="background-color: var(--sc-success);"
          />
          Zero-Server &middot; Tor v3 E2EE &middot; Local Only &middot; 18+
        </div>

        <h1 class="text-4xl sm:text-5xl font-bold tracking-tight leading-tight">
          Private messaging with no account, no phone number, and no server.
        </h1>

        <p
          class="text-base sm:text-lg max-w-2xl leading-relaxed"
          style="color: var(--sc-muted);"
        >
          Scytalo is an Android messenger built with Flutter and Tor v3 onion services.
          Your keys, contacts, encrypted chats, and media exist solely on your device.
        </p>

        <div class="flex flex-wrap items-center gap-3 pt-1">
          <a
            v-if="SCYTALO_CONFIG.playStoreUrl"
            :href="SCYTALO_CONFIG.playStoreUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-5 py-3 rounded-xl font-semibold text-sm no-underline transition-opacity hover:opacity-90"
            style="background-color: var(--sc-primary); color: var(--sc-primary-fg);"
          >
            Get it on Google Play
          </a>
          <span
            v-else
            class="inline-flex items-center gap-2 px-5 py-3 rounded-xl font-semibold text-sm border"
            style="background-color: var(--sc-card); border-color: var(--sc-border); color: var(--sc-text);"
          >
            Android &middot; Google Play Review Pending
          </span>

          <NuxtLink
            to="/docs"
            class="inline-flex items-center gap-2 px-5 py-3 rounded-xl font-semibold text-sm no-underline transition-opacity hover:opacity-90"
            :style="
              SCYTALO_CONFIG.playStoreUrl
                ? { backgroundColor: 'var(--sc-card)', border: '1px solid var(--sc-border)', color: 'var(--sc-text)' }
                : { backgroundColor: 'var(--sc-primary)', color: 'var(--sc-primary-fg)' }
            "
          >
            Read User Guide
          </NuxtLink>

          <NuxtLink
            to="/privacy"
            class="inline-flex items-center gap-2 px-4 py-3 rounded-xl font-semibold text-sm no-underline hover:underline"
            style="color: var(--sc-muted);"
          >
            Privacy Policy
          </NuxtLink>
        </div>
      </div>

      <div class="lg:col-span-5 flex justify-center">
        <AppScreenshot
          src="/images/screenshots/home.png"
          alt="Scytalo Home screen showing borderless chat list, unread badges, filter pills, and green Tor status light"
          caption="Clean borderless chat list with live Tor status light"
          eager
        />
      </div>
    </section>

    <!-- 3-step How It Works -->
    <section class="space-y-5">
      <div class="space-y-1">
        <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">
          How it works in 3 steps
        </h2>
        <p
          class="text-sm sm:text-base"
          style="color: var(--sc-muted);"
        >
          No signup emails, no SMS verification, and no cloud backup servers anywhere in between.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <article
          v-for="step in steps"
          :key="step.number"
          class="sc-card p-5 space-y-2.5"
        >
          <div
            class="w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold"
            style="background-color: var(--sc-primary-soft); color: var(--sc-primary);"
          >
            {{ step.number }}
          </div>
          <h3 class="text-base font-bold">
            {{ step.title }}
          </h3>
          <p
            class="text-sm leading-relaxed"
            style="color: var(--sc-muted);"
          >
            {{ step.description }}
          </p>
        </article>
      </div>
    </section>

    <!-- Visual Tour -->
    <section class="space-y-6">
      <div class="flex flex-wrap items-end justify-between gap-4">
        <div class="space-y-1">
          <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">
            Inside the app
          </h2>
          <p
            class="text-sm sm:text-base"
            style="color: var(--sc-muted);"
          >
            Click any screenshot to zoom in and explore details.
          </p>
        </div>
        <NuxtLink
          to="/docs"
          class="text-sm font-semibold underline"
          style="color: var(--sc-primary);"
        >
          Full step-by-step guide &rarr;
        </NuxtLink>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <article
          v-for="tour in tours"
          :key="tour.title"
          class="sc-card p-5 flex flex-col gap-4"
        >
          <AppScreenshot
            :src="tour.src"
            :alt="tour.alt"
            :caption="tour.caption"
          />
          <div class="space-y-1.5 mt-auto">
            <h3 class="text-base font-bold">
              {{ tour.title }}
            </h3>
            <p
              class="text-sm leading-relaxed"
              style="color: var(--sc-muted);"
            >
              {{ tour.description }}
            </p>
          </div>
        </article>
      </div>
    </section>

    <!-- Tablet & Foldable Showcase -->
    <section class="sc-card p-6 sm:p-8 space-y-6">
      <div class="max-w-2xl space-y-2">
        <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">
          Built for phones, tablets &amp; foldables
        </h2>
        <p
          class="text-sm sm:text-base leading-relaxed"
          style="color: var(--sc-muted);"
        >
          On wider screens, Scytalo automatically switches to a borderless two-pane split view
          with a draggable divider and physical hinge awareness — no clipped buttons or awkward stretched layouts.
        </p>
      </div>
      <AppScreenshot
        src="/images/screenshots/tablet-split.png"
        alt="Scytalo tablet two-pane layout with chat list on the left and encrypted conversation on the right"
        caption="Adaptive two-pane split view on Android tablets and unfolded devices"
        variant="tablet"
      />
    </section>

    <!-- Security Specs Strip -->
    <section class="sc-card p-6 grid grid-cols-2 sm:grid-cols-4 gap-6">
      <div>
        <div
          class="text-xs font-semibold uppercase tracking-wider"
          style="color: var(--sc-subtle);"
        >
          Encryption
        </div>
        <div class="mt-1 text-sm font-bold">
          AES-256 + Ed25519 / X25519
        </div>
      </div>
      <div>
        <div
          class="text-xs font-semibold uppercase tracking-wider"
          style="color: var(--sc-subtle);"
        >
          Transport
        </div>
        <div class="mt-1 text-sm font-bold">
          Direct Tor v3 .onion
        </div>
      </div>
      <div>
        <div
          class="text-xs font-semibold uppercase tracking-wider"
          style="color: var(--sc-subtle);"
        >
          Data Collected
        </div>
        <div
          class="mt-1 text-sm font-bold"
          style="color: var(--sc-success);"
        >
          Zero
        </div>
      </div>
      <div>
        <div
          class="text-xs font-semibold uppercase tracking-wider"
          style="color: var(--sc-subtle);"
        >
          Audience
        </div>
        <div class="mt-1 text-sm font-bold">
          Adults 18+ Only
        </div>
      </div>
    </section>
  </div>
</template>
