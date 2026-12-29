<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

useHead({
  title: 'User Guide — Scytalo'
})

const sections = [
  { id: 'setup', label: '1. Setup & Vault' },
  { id: 'home', label: '2. Home & Tor Light' },
  { id: 'adding-contacts', label: '3. Add Friends' },
  { id: 'messaging', label: '4. Chat & Media' },
  { id: 'groups', label: '5. Private Groups' },
  { id: 'settings', label: '6. Security & Themes' },
  { id: 'tablets', label: '7. Tablets & Foldables' },
  { id: 'limitations', label: '8. Security Boundaries' },
  { id: 'faq', label: '9. FAQ' }
]

const faqs = [
  {
    q: 'Why does a friend appear offline when they have the app open?',
    a: 'Tor onion descriptors can take 15–60 seconds to propagate after launching the app or switching networks. Pull down on the Home screen to refresh presence, or tap the glowing Tor status light at the top to check bootstrap progress.'
  },
  {
    q: 'Can I recover my messages on a new phone or if I forget both password and PIN?',
    a: 'No. Android cloud backups and device-to-device data extraction are intentionally disabled, and there is no server holding your keys. Forgetting both your password and 6-char Quick PIN — or clearing app data — permanently erases your vault.'
  },
  {
    q: 'Does Scytalo support voice or video calls?',
    a: 'Not currently. Live calling over Tor introduces high latency and degrades reliability, so Scytalo supports encrypted voice notes instead.'
  },
  {
    q: 'Do my friends see the nickname I type for myself?',
    a: 'No. Both your own nickname and the aliases you assign to contacts stay strictly on your own device and are never sent over Tor.'
  },
  {
    q: 'Does changing the accent colour restart the app?',
    a: 'No. Scytalo applies the new accent colour immediately and defers updating your Android home screen icon until you leave the app.'
  },
  {
    q: 'What happens to Biometric Unlock if I add a new fingerprint on my phone?',
    a: 'Android automatically invalidates Scytalo\'s hardware Keystore key whenever device biometrics change. Scytalo disables biometric unlock immediately and asks for your vault password or Quick PIN until you re-enable it.'
  }
]
</script>

<template>
  <div class="space-y-8">
    <header
      class="space-y-3 pb-6 border-b"
      style="border-color: var(--sc-border);"
    >
      <h1 class="text-3xl sm:text-4xl font-bold tracking-tight">
        User Documentation
      </h1>
      <p
        class="text-base max-w-2xl leading-relaxed"
        style="color: var(--sc-muted);"
      >
        Visual step-by-step guide to setting up Scytalo, verifying friends, sending encrypted media,
        and staying private on Android phones, tablets, and foldables. Click any screenshot to zoom in.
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

    <!-- 1. Setup & Vault -->
    <section
      id="setup"
      class="sc-card p-6 scroll-mt-20 grid grid-cols-1 md:grid-cols-12 gap-6 items-center"
    >
      <div class="md:col-span-7 space-y-3">
        <h2 class="text-xl font-bold">
          1. Getting Started &amp; 18+ Onboarding
        </h2>
        <p
          class="text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          Scytalo generates your Ed25519 + X25519 keys and Tor v3 <span class="sc-code">.onion</span>
          address directly on your device — no email, phone number, or account server.
        </p>
        <ul
          class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          <li><strong style="color: var(--sc-text);">Local nickname (optional):</strong> Stored strictly on this phone, never uploaded.</li>
          <li><strong style="color: var(--sc-text);">Vault Password (min 8 chars):</strong> Wraps your SQLCipher database key and stays usable even if your PIN is paused after repeated wrong tries.</li>
          <li><strong style="color: var(--sc-text);">Quick PIN (6 letters or numbers):</strong> Faster daily unlock. Either your password or PIN unlocks Scytalo.</li>
          <li><strong style="color: var(--sc-text);">18+ confirmation:</strong> A local self-attestation checkbox required before creating an identity. Zero birthdate or ID data is stored or transmitted.</li>
          <li><strong style="color: var(--sc-text);">No recovery exists:</strong> Keep your password and PIN safe — there are no reset links.</li>
        </ul>
      </div>
      <div class="md:col-span-5">
        <AppScreenshot
          src="/images/screenshots/onboarding.png"
          alt="Scytalo Onboarding screen with nickname, Vault Password, 6-char Quick PIN, No Recovery warning, and 18+ confirmation checkbox"
          caption="Local vault setup & 18+ confirmation"
        />
      </div>
    </section>

    <!-- 2. Home Screen & Tor Status Light -->
    <section
      id="home"
      class="sc-card p-6 scroll-mt-20 grid grid-cols-1 md:grid-cols-12 gap-6 items-center"
    >
      <div class="md:col-span-5 order-2 md:order-1">
        <AppScreenshot
          src="/images/screenshots/home.png"
          alt="Scytalo Home screen with filter pills, unread badges, and Tor status light"
          caption="Unified chat list with All / Unread / Groups filters"
        />
      </div>
      <div class="md:col-span-7 order-1 md:order-2 space-y-3">
        <h2 class="text-xl font-bold">
          2. Home Screen, Filters &amp; Tor Status Light
        </h2>
        <ul
          class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          <li><strong style="color: var(--sc-text);">Filter pills:</strong> Quickly switch between <strong style="color: var(--sc-text);">All</strong>, <strong style="color: var(--sc-text);">Unread</strong>, and <strong style="color: var(--sc-text);">Groups</strong> (single-select, unified chronological list).</li>
          <li><strong style="color: var(--sc-text);">Unread badges:</strong> Bold name/preview plus your accent badge and timestamp show unread messages at a glance.</li>
          <li><strong style="color: var(--sc-text);">Presence dot:</strong> The coloured dot on each contact avatar shows live reachability (green = online, amber = checking, grey = offline, red = blocked). Pull down to refresh.</li>
          <li><strong style="color: var(--sc-text);">Tor status light:</strong> Tap the glowing dot next to &ldquo;Scytalo&rdquo; in the top bar to view live bootstrap progress or restart Tor.</li>
          <li><strong style="color: var(--sc-text);">Invisible mode:</strong> Stops advertising your own <span class="sc-code">.onion</span> service while still letting you check friends who are online.</li>
        </ul>
      </div>
    </section>

    <!-- 3. Adding Friends -->
    <section
      id="adding-contacts"
      class="sc-card p-6 scroll-mt-20 grid grid-cols-1 md:grid-cols-12 gap-6 items-center"
    >
      <div class="md:col-span-7 space-y-3">
        <h2 class="text-xl font-bold">
          3. Adding Friends (Mutual QR Exchange)
        </h2>
        <p
          class="text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          There is no public directory or username search. Both users must add each other&apos;s
          <span class="sc-code">scytalo://v1/…</span> invite token before messaging or online checks are allowed.
        </p>
        <ol
          class="list-decimal pl-5 space-y-2 text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          <li>Tap the circular <strong style="color: var(--sc-text);">+</strong> button on the Home screen.</li>
          <li>Show your QR code or tap <strong style="color: var(--sc-text);">Copy ID</strong> / <strong style="color: var(--sc-text);">Share</strong> to send it out-of-band.</li>
          <li>Switch to <strong style="color: var(--sc-text);">Add Friend</strong> to scan their QR code or paste their token, and choose a local alias.</li>
          <li>Once both devices add each other, tap the lock icon inside the chat header to compare your <strong style="color: var(--sc-text);">Safety Code</strong>.</li>
        </ol>
      </div>
      <div class="md:col-span-5">
        <AppScreenshot
          src="/images/screenshots/add-contact.png"
          alt="Scytalo Mutual Contact Exchange screen showing QR code and invite token"
          caption="Mutual exchange keeps strangers out (404)"
        />
      </div>
    </section>

    <!-- 4. Chat, Replies & Media -->
    <section
      id="messaging"
      class="sc-card p-6 scroll-mt-20 grid grid-cols-1 md:grid-cols-12 gap-6 items-center"
    >
      <div class="md:col-span-5 order-2 md:order-1">
        <AppScreenshot
          src="/images/screenshots/chat.png"
          alt="Scytalo encrypted chat screen with reply quote, delivered/read ticks, and Signal-style composer"
          caption="Signal-style composer with reply quotes & receipts"
        />
      </div>
      <div class="md:col-span-7 order-1 md:order-2 space-y-3">
        <h2 class="text-xl font-bold">
          4. Messaging, Attachments &amp; Offline Queue
        </h2>
        <ul
          class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          <li><strong style="color: var(--sc-text);">Offline queue:</strong> If your contact is offline, messages and attachments stay encrypted locally and flush automatically once both devices are online.</li>
          <li><strong style="color: var(--sc-text);">Photos, videos &amp; files:</strong> Tap <strong style="color: var(--sc-text);">+</strong> (or the camera icon) in the composer. Photos are resized and stripped of EXIF/GPS metadata before encryption.</li>
          <li><strong style="color: var(--sc-text);">Voice notes:</strong> Tap the microphone button to record and send encrypted audio messages.</li>
          <li><strong style="color: var(--sc-text);">Replies &amp; actions:</strong> Swipe right or long-press a message to reply, copy text, or delete that message locally.</li>
          <li><strong style="color: var(--sc-text);">Read receipts:</strong> Single check = delivered; double check = read (matching your bubble text colour).</li>
          <li><strong style="color: var(--sc-text);">External link warning:</strong> No link thumbnails or previews are auto-fetched. Tapping a link always warns you before opening outside Tor.</li>
        </ul>
      </div>
    </section>

    <!-- 5. Private Groups -->
    <section
      id="groups"
      class="sc-card p-6 scroll-mt-20 space-y-3"
    >
      <div class="flex flex-wrap items-center gap-2">
        <h2 class="text-xl font-bold">
          5. Private Groups (Up to 5 Members)
        </h2>
        <span
          class="px-2.5 py-0.5 rounded-full text-xs font-semibold"
          style="background-color: var(--sc-primary-soft); color: var(--sc-primary);"
        >
          Zero-Server Fan-Out
        </span>
      </div>
      <p
        class="text-sm leading-relaxed max-w-3xl"
        style="color: var(--sc-muted);"
      >
        Tap the <strong style="color: var(--sc-text);">New Group</strong> icon in the Home app bar to create a private group with up to
        <strong style="color: var(--sc-text);">4 unblocked contacts (5 people total including you)</strong>.
        Because there is no central server, each message is encrypted individually and delivered directly to every member over Tor.
      </p>
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-1 text-sm">
        <div class="sc-card-muted p-4 space-y-1">
          <div class="font-semibold">
            Full Feature Parity
          </div>
          <div
            class="text-xs leading-relaxed"
            style="color: var(--sc-muted);"
          >
            Text, replies, images, videos, files, and voice notes all work inside groups.
          </div>
        </div>
        <div class="sc-card-muted p-4 space-y-1">
          <div class="font-semibold">
            10 MB Media Cap
          </div>
          <div
            class="text-xs leading-relaxed"
            style="color: var(--sc-muted);"
          >
            Group attachments are capped at 10 MB so peer-to-peer fan-out stays fast and reliable.
          </div>
        </div>
        <div class="sc-card-muted p-4 space-y-1">
          <div class="font-semibold">
            Leave &amp; Delete
          </div>
          <div
            class="text-xs leading-relaxed"
            style="color: var(--sc-muted);"
          >
            Tap the group header info icon anytime to view members or leave and delete local history.
          </div>
        </div>
      </div>
    </section>

    <!-- 6. Security, Vault & Themes -->
    <section
      id="settings"
      class="sc-card p-6 scroll-mt-20 grid grid-cols-1 md:grid-cols-12 gap-6 items-center"
    >
      <div class="md:col-span-7 space-y-3">
        <h2 class="text-xl font-bold">
          6. Privacy Controls, Vault Lock &amp; Appearance
        </h2>
        <ul
          class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          <li><strong style="color: var(--sc-text);">Appearance &amp; dynamic icon:</strong> Pick Dark, Light, or System theme plus 6 WCAG-checked accent colours. The Android home screen icon updates automatically when you leave the app (no forced restart).</li>
          <li><strong style="color: var(--sc-text);">Screen Security:</strong> Blocks screenshots, screen recording, and casting via <span class="sc-code">FLAG_SECURE</span>, and shields chat contents in Recent Apps while keeping the Scytalo card visible (ON by default; toggleable in Settings).</li>
          <li><strong style="color: var(--sc-text);">Vault Security &amp; Biometrics:</strong> Choose auto-lock timeout (<span class="sc-code">Immediately</span>, <span class="sc-code">1 min</span>, <span class="sc-code">5 min</span>, or <span class="sc-code">15 min</span>), lock manually, change your password / Quick PIN, or opt into <strong style="color: var(--sc-text);">Fingerprint / Biometric Unlock</strong> (OFF by default; hardware-backed Android Keystore slot that auto-disables if a new fingerprint is enrolled).</li>
          <li><strong style="color: var(--sc-text);">Emergency Reset (Duress Passcode):</strong> Opt-in and OFF by default. A separate 6-character code (different from your Password and Quick PIN) that silently wipes all local chats, contacts, media, and keys and opens a fresh empty vault with no warning — irreversible.</li>
          <li><strong style="color: var(--sc-text);">Block Contact:</strong> Keeps your chat history while silently rejecting all future pings and messages (404).</li>
          <li><strong style="color: var(--sc-text);">Delete Contact:</strong> Permanently removes the contact, local chat history, and attachments.</li>
          <li><strong style="color: var(--sc-text);">Wipe Identity &amp; Data Forever:</strong> Destroys your Keystore key, SQLCipher database, contacts, chats, and Tor v3 keys permanently.</li>
        </ul>
      </div>
      <div class="md:col-span-5">
        <AppScreenshot
          src="/images/screenshots/settings.png"
          alt="Scytalo Privacy and Tor Settings screen showing Appear Offline, theme selector, accent colours, vault auto-lock, and Tor status"
          caption="Custom accent themes, vault lock & Tor network controls"
        />
      </div>
    </section>

    <!-- 7. Tablets & Foldables -->
    <section
      id="tablets"
      class="sc-card p-6 space-y-5 scroll-mt-20"
    >
      <div class="max-w-2xl space-y-2">
        <h2 class="text-xl font-bold">
          7. Tablets &amp; Foldables
        </h2>
        <p
          class="text-sm leading-relaxed"
          style="color: var(--sc-muted);"
        >
          Whenever your window is wide enough, Scytalo displays a borderless two-pane layout with your chat list
          on the left and the active conversation on the right. Drag the center pill handle to resize panes on tablets,
          or unfold a foldable phone to align cleanly around the hinge.
        </p>
      </div>
      <AppScreenshot
        src="/images/screenshots/tablet-split.png"
        alt="Scytalo tablet two-pane split screen showing borderless chat list and active encrypted chat"
        caption="Borderless two-pane layout with draggable divider"
        variant="tablet"
      />
    </section>

    <!-- 8. Security Boundaries & Known Limitations (v1.1) -->
    <section
      id="limitations"
      class="sc-card p-6 scroll-mt-20 space-y-4"
    >
      <div class="flex flex-wrap items-center gap-2">
        <h2 class="text-xl font-bold">
          8. Security Boundaries &amp; Known Limitations
        </h2>
        <span
          class="px-2.5 py-0.5 rounded-full text-xs font-semibold"
          style="background-color: var(--sc-warning-soft); color: var(--sc-warning);"
        >
          Current Play Store v1.1.0
        </span>
      </div>
      <p
        class="text-sm leading-relaxed max-w-3xl"
        style="color: var(--sc-muted);"
      >
        Scytalo provides <strong style="color: var(--sc-text);">private, zero-server, end-to-end encrypted messaging over Tor</strong>
        &mdash; not guaranteed untraceability. Knowing what the current Play Store Closed Testing release
        (<span class="sc-code">v1.1.0</span>) does <strong style="color: var(--sc-text);">not</strong> protect against helps you use it safely:
      </p>
      <ul
        class="list-disc pl-5 space-y-2 text-sm leading-relaxed"
        style="color: var(--sc-muted);"
      >
        <li><strong style="color: var(--sc-text);">Compromised device, spyware, or root access:</strong> Malware, root access, or cloud-synced keyboards on an unlocked phone can read what is on screen, typed text, or memory. <span class="sc-code">FLAG_SECURE</span> only blocks standard OS capture APIs.</li>
        <li><strong style="color: var(--sc-text);">Recipient trust:</strong> Encryption ends at your contact&apos;s screen. Scytalo cannot stop a recipient from photographing their screen, exporting received media, or using a compromised phone.</li>
        <li><strong style="color: var(--sc-text);">Network metadata &amp; Global Passive Adversary:</strong> Your ISP or Wi-Fi can see that you connect to Tor (bridges such as <span class="sc-code">obfs4</span>/Snowflake are not yet supported). Tor does not protect against a nation-state observing both peers&apos; networks simultaneously (end-to-end timing and volume correlation). Both peers must currently keep the app open in the foreground for delivery.</li>
        <li><strong style="color: var(--sc-text);">Human OPSEC &amp; distribution:</strong> Sharing <span class="sc-code">scytalo://</span> invite tokens over SMS, WhatsApp, or email ties your identity to your keys. Opening external links leaves Tor and exposes your IP address and DNS lookup. Installing via Google Play links the install to your Google account. A weak password or 6-character Quick PIN is easier to brute-force offline if raw device storage is extracted.</li>
        <li><strong style="color: var(--sc-text);">Local storage caveats in v1.1.0:</strong> While all database rows (messages, contacts, groups, and keys) are encrypted in AES-256 SQLCipher under your Vault key, <strong style="color: var(--sc-text);">saved media files in v1.1.0 rely on Android&apos;s private app sandbox and OS file-based encryption</strong> (Vault-key local media encryption is arriving in the next release). Tor&apos;s native daemon also stores its <span class="sc-code">.onion</span> hidden-service key (<span class="sc-code">scytalo_tor_hs</span>) inside the app sandbox so Tor can boot directly (not wrapped by your Vault passphrase, though wiped on full wipe or duress reset).</li>
        <li><strong style="color: var(--sc-text);">Protocol &amp; audit status:</strong> Scytalo uses standard audited primitives (<span class="sc-code">Ed25519</span>, <span class="sc-code">X25519</span>, <span class="sc-code">AES-256-GCM</span>, <span class="sc-code">HKDF-SHA256</span>, SQLCipher, Tor), currently with static <span class="sc-code">X25519</span> (Double Ratchet forward secrecy and hybrid post-quantum <span class="sc-code">ML-KEM-768</span> are planned for a future major release). The full app has not yet undergone an independent third-party security audit.</li>
      </ul>
    </section>

    <!-- 9. Collapsible FAQ -->
    <section
      id="faq"
      class="space-y-3 scroll-mt-20"
    >
      <h2 class="text-xl font-bold">
        9. Frequently Asked Questions
      </h2>
      <div class="space-y-2.5">
        <details
          v-for="item in faqs"
          :key="item.q"
          class="sc-card px-5 py-4 group"
        >
          <summary class="cursor-pointer font-semibold text-sm list-none flex items-center justify-between gap-4">
            <span>{{ item.q }}</span>
            <span
              class="text-lg leading-none transition-transform group-open:rotate-45 shrink-0"
              style="color: var(--sc-primary);"
              aria-hidden="true"
            >+</span>
          </summary>
          <p
            class="mt-3 text-sm leading-relaxed"
            style="color: var(--sc-muted);"
          >
            {{ item.a }}
          </p>
        </details>
      </div>

      <p
        class="pt-2 text-sm"
        style="color: var(--sc-muted);"
      >
        Need help or want to report a safety issue? Email
        <a
          :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
          class="underline"
          style="color: var(--sc-primary);"
        >{{ SCYTALO_CONFIG.contactEmail }}</a>.
        Read our
        <NuxtLink
          to="/privacy"
          class="underline"
          style="color: var(--sc-primary);"
        >Privacy Policy</NuxtLink>
        and
        <NuxtLink
          to="/child-safety"
          class="underline"
          style="color: var(--sc-primary);"
        >Child Safety Standards</NuxtLink>.
      </p>
    </section>
  </div>
</template>
