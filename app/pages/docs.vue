<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

useHead({
  title: 'User Guide — Scytalo'
})

const sections = [
  { id: 'getting-started', label: 'Getting Started' },
  { id: 'adding-contacts', label: 'Adding Contacts' },
  { id: 'messaging', label: 'Messaging & Media' },
  { id: 'groups', label: 'Private Groups' },
  { id: 'tor-invisible', label: 'Tor & Invisible Mode' },
  { id: 'security', label: 'Security & Vault' },
  { id: 'faq', label: 'FAQ' }
]
</script>

<template>
  <div class="space-y-8 max-w-3xl">
    <header
      class="space-y-3 pb-6 border-b"
      style="border-color: var(--sc-border);"
    >
      <h1 class="text-3xl sm:text-4xl font-bold tracking-tight">
        User Documentation
      </h1>
      <p
        class="text-base leading-relaxed"
        style="color: var(--sc-muted);"
      >
        Everything you need to set up, verify, and safely use Scytalo on Android phones, tablets, and foldables.
      </p>
      <div class="flex flex-wrap gap-2 pt-2">
        <a
          v-for="s in sections"
          :key="s.id"
          :href="`#${s.id}`"
          class="px-3 py-1 rounded-full text-xs font-semibold no-underline"
          style="background-color: var(--sc-primary-soft); color: var(--sc-primary);"
        >
          {{ s.label }}
        </a>
      </div>
    </header>

    <section
      id="getting-started"
      class="sc-card p-6 space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        1. Getting Started &amp; 18+ Onboarding
      </h2>
      <ul
        class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <li><strong style="color: var(--sc-text);">Optional local nickname:</strong> Stored strictly on your device. It is never uploaded or sent to anyone over Tor.</li>
        <li><strong style="color: var(--sc-text);">Vault Password (min 8 characters):</strong> Required to wrap your SQLCipher database key and recover access if your Quick PIN is paused.</li>
        <li><strong style="color: var(--sc-text);">Quick PIN (6 letters or numbers):</strong> A faster unlock option you can use daily. Either your password or PIN unlocks Scytalo.</li>
        <li><strong style="color: var(--sc-text);">18+ confirmation:</strong> Scytalo is strictly for adults aged 18 and older. Confirming this checkbox performs no identity check and stores no birthdate or PII.</li>
        <li><strong style="color: var(--sc-text);">No recovery exists:</strong> If you forget both your password and PIN — or uninstall / clear app storage — your local identity and messages are lost forever.</li>
      </ul>
    </section>

    <section
      id="adding-contacts"
      class="sc-card p-6 space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        2. Mutual Contact Exchange
      </h2>
      <p
        class="text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        Scytalo uses mutual cryptographic authorization. Both you and your friend must add each other&apos;s invite token (<span class="sc-code">scytalo://v1/…</span>) before messages or online presence checks are allowed.
      </p>
      <ol
        class="list-decimal pl-5 space-y-2 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <li>Tap the circular <strong style="color: var(--sc-text);">+</strong> button on the Home screen and share your QR code or copy your invite ID.</li>
        <li>Have your friend scan your QR or paste your token under <strong style="color: var(--sc-text);">Add Friend</strong>, and assign whatever local alias they prefer.</li>
        <li>Repeat in reverse so both devices authorize each other&apos;s public keys.</li>
        <li>Verify your <strong style="color: var(--sc-text);">Safety Code</strong> (lock icon inside the chat header) in person or on a voice call to rule out impersonation.</li>
      </ol>
    </section>

    <section
      id="messaging"
      class="sc-card p-6 space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        3. Messaging, Offline Queue &amp; Attachments
      </h2>
      <ul
        class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <li><strong style="color: var(--sc-text);">Offline queue:</strong> If your contact is offline, messages and attachments stay encrypted in your local queue and send automatically once both devices are online over Tor.</li>
        <li><strong style="color: var(--sc-text);">Media &amp; voice notes:</strong> Tap <strong style="color: var(--sc-text);">+</strong> in the composer for Gallery photos, Camera capture, Videos, or Files. Photos are resized and stripped of EXIF/GPS metadata before encryption. Hold/tap the microphone icon for encrypted voice notes.</li>
        <li><strong style="color: var(--sc-text);">Replies &amp; message actions:</strong> Swipe right or long-press a message to reply, copy text, or delete that specific message locally.</li>
        <li><strong style="color: var(--sc-text);">Link safety:</strong> Scytalo never fetches link thumbnails or previews. Tapping any web link always displays a warning before opening in your external browser outside Tor.</li>
        <li><strong style="color: var(--sc-text);">Read receipts:</strong> Single check = delivered to peer device; double check = read by peer (matching your bubble text colour).</li>
      </ul>
    </section>

    <section
      id="groups"
      class="sc-card p-6 space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        4. Private Groups (Up to 5 Members)
      </h2>
      <p
        class="text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        Because Scytalo has no central server, group messages are encrypted separately and fanned out directly to each member over Tor. Groups are capped at <strong style="color: var(--sc-text);">5 people total</strong> (you + up to 4 unblocked contacts) so performance remains reliable on phones.
      </p>
      <p
        class="text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        All 1:1 features — text, replies, images, videos, files, and voice notes — work in groups (with a 10 MB per-attachment limit to keep fan-out fast).
      </p>
    </section>

    <section
      id="tor-invisible"
      class="sc-card p-6 space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        5. Tor Status Light &amp; Invisible Mode
      </h2>
      <ul
        class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <li><strong style="color: var(--sc-text);">Status light:</strong> The glowing dot next to &ldquo;Scytalo&rdquo; in the top bar shows live Tor health (green = connected, amber = bootstrapping, grey = invisible/stopped, red = error). Tap it to inspect details or restart Tor.</li>
        <li><strong style="color: var(--sc-text);">Invisible mode:</strong> Stops advertising your own <span class="sc-code">.onion</span> service while still letting you check friends who are online.</li>
        <li><strong style="color: var(--sc-text);">Battery note:</strong> Android may suspend background apps aggressively. Keep both devices open or recently active when exchanging queued messages.</li>
      </ul>
    </section>

    <section
      id="security"
      class="sc-card p-6 space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        6. Security Controls &amp; Appearance
      </h2>
      <ul
        class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <li><strong style="color: var(--sc-text);">Block Contact:</strong> Keeps your local chat history, but silently rejects all future pings and messages from that key (404).</li>
        <li><strong style="color: var(--sc-text);">Delete Contact:</strong> Permanently removes the contact, local chat history, and attachments.</li>
        <li><strong style="color: var(--sc-text);">Wipe Identity &amp; Data Forever:</strong> In <strong style="color: var(--sc-text);">Settings &rarr; Danger Zone</strong>, irreversibly destroys your Keystore key, SQLCipher database, contacts, chats, and Tor v3 keys.</li>
        <li><strong style="color: var(--sc-text);">Accent colours &amp; launcher icon:</strong> Choose Dark, Light, or System theme plus 6 WCAG-checked accent colours. Your home screen icon updates automatically when you leave the app (no forced restart).</li>
        <li><strong style="color: var(--sc-text);">Tablets &amp; foldables:</strong> Automatically switches to a borderless two-pane split view with a draggable divider and physical hinge awareness on wide screens.</li>
      </ul>
    </section>

    <section
      id="faq"
      class="sc-card p-6 space-y-4 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        7. Frequently Asked Questions
      </h2>
      <div
        class="space-y-3 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <div>
          <p
            class="font-semibold"
            style="color: var(--sc-text);"
          >
            Why does a friend appear offline when they have the app open?
          </p>
          <p>Tor onion descriptors can take 15–60 seconds to propagate after app launch or switching networks. Pull down on the Home screen to refresh presence, or check both Tor status lights.</p>
        </div>
        <div>
          <p
            class="font-semibold"
            style="color: var(--sc-text);"
          >
            Can I recover my messages on a new phone?
          </p>
          <p>No. Cloud backups and device-to-device data extraction are intentionally disabled so your private keys never leave the device.</p>
        </div>
        <div>
          <p
            class="font-semibold"
            style="color: var(--sc-text);"
          >
            Does Scytalo support voice or video calls?
          </p>
          <p>Not currently. Real-time calling over Tor introduces high latency and degrades reliability; encrypted voice notes are supported instead.</p>
        </div>
        <div>
          <p
            class="font-semibold"
            style="color: var(--sc-text);"
          >
            Need help or want to report a safety issue?
          </p>
          <p>
            Email <a
              :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
              class="underline"
              style="color: var(--sc-primary);"
            >{{ SCYTALO_CONFIG.contactEmail }}</a>.
            For Child Safety Standards, visit
            <NuxtLink
              to="/child-safety"
              class="underline"
              style="color: var(--sc-primary);"
            >/child-safety</NuxtLink>.
          </p>
        </div>
      </div>
    </section>
  </div>
</template>
