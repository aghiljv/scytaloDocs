<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

useHead({
  title: 'Scytalo — Zero-Server Tor E2EE Messaging'
})

const features = [
  {
    title: 'Zero Developer Servers',
    description:
      'No backend, no cloud database, no push-notification relay, and no signup. The developer cannot count users or inspect messages.'
  },
  {
    title: 'Mutual Tor v3 Authorization',
    description:
      'Both people must exchange cryptographic invite tokens out-of-band. Strangers cannot discover you, message you, or check if you are online.'
  },
  {
    title: 'Media, Voice Notes & Groups',
    description:
      'Send E2EE text, EXIF-stripped photos, videos, files, voice notes, and replies in 1:1 chats or private groups of up to 5 members.'
  },
  {
    title: 'Password + Quick PIN Vault',
    description:
      'Your local AES-256 SQLCipher database is wrapped with both a full password and a 6-character alphanumeric Quick PIN with auto-lock and cooldown protection.'
  },
  {
    title: 'Custom Themes & Dynamic Icon',
    description:
      'Dark Privacy and Light modes follow your system by default, with 6 WCAG-contrast accent colours and matching Android launcher icons.'
  },
  {
    title: 'Phone, Tablet & Foldable Ready',
    description:
      'Clean borderless Signal-style chat list on phones, automatic resizable two-pane split layout with hinge awareness on tablets and foldables.'
  }
]
</script>

<template>
  <div class="space-y-12">
    <section class="pt-4 sm:pt-8 space-y-6">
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

      <h1 class="text-4xl sm:text-5xl font-bold tracking-tight leading-tight max-w-3xl">
        Private messaging with no account, no phone number, and no server.
      </h1>

      <p
        class="text-base sm:text-lg max-w-2xl leading-relaxed"
        style="color: var(--sc-muted);"
      >
        Scytalo is an Android messaging app built with Flutter and Tor v3 onion services.
        Your identity, contacts, encrypted chats, and media exist solely on your device.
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
    </section>

    <section class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
      <article
        v-for="item in features"
        :key="item.title"
        class="sc-card p-5 space-y-2"
      >
        <h2
          class="text-base font-bold"
          style="color: var(--sc-text);"
        >
          {{ item.title }}
        </h2>
        <p
          class="text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          {{ item.description }}
        </p>
      </article>
    </section>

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
