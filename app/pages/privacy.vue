<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

useHead({
  title: 'Privacy Policy — Scytalo'
})
</script>

<template>
  <div class="space-y-6 max-w-3xl">
    <header
      class="space-y-2 pb-6 border-b"
      style="border-color: var(--sc-border);"
    >
      <h1 class="text-3xl sm:text-4xl font-bold tracking-tight">
        Privacy Policy
      </h1>
      <p
        class="text-sm"
        style="color: var(--sc-subtle);"
      >
        Effective Date: {{ SCYTALO_CONFIG.effectiveDate }} &middot;
        Package ID: <span class="sc-code">{{ SCYTALO_CONFIG.packageId }}</span> &middot;
        Contact:
        <a
          :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
          class="underline"
          style="color: var(--sc-primary);"
        >{{ SCYTALO_CONFIG.contactEmail }}</a>
      </p>
    </header>

    <section
      class="rounded-2xl p-5 border space-y-2"
      style="background-color: var(--sc-warning-soft); border-color: var(--sc-warning);"
    >
      <h2
        class="text-base font-bold"
        style="color: var(--sc-warning);"
      >
        18+ Adult-Only Service
      </h2>
      <p
        class="text-sm leading-relaxed"
        style="color: var(--sc-text);"
      >
        Scytalo is strictly intended for adults aged 18 and older. It is not directed to, marketed to,
        or intended for children or minors under 18. Inside the app, users must self-confirm they are
        at least 18 years old before creating a local identity. No birthdate, ID, or personal data is collected.
      </p>
    </section>

    <section
      class="sc-card p-6 space-y-4 text-sm leading-relaxed"
      style="color: var(--sc-muted);"
    >
      <h2
        class="text-xl font-bold"
        style="color: var(--sc-text);"
      >
        Zero-Server Architecture
      </h2>
      <p>
        Scytalo is a zero-server, end-to-end encrypted peer-to-peer messaging application.
        Because the developer operates no backend servers, Scytalo is designed so the developer
        cannot collect, read, store, share, or sell user data.
      </p>

      <h3
        class="text-base font-bold pt-2"
        style="color: var(--sc-text);"
      >
        Data We Collect
      </h3>
      <p><strong style="color: var(--sc-text);">None.</strong></p>
      <ul class="list-disc pl-5 space-y-1.5">
        <li>No account registration, email address, phone number, username directory, or legal name is required or collected.</li>
        <li>No backend servers, cloud backups, push-notification relays, or developer-operated databases exist.</li>
        <li>No analytics, telemetry, advertising SDKs, behavioral tracking, or third-party crash reporters are included.</li>
        <li>No personal or device data is shared with third parties or data brokers.</li>
      </ul>

      <h3
        class="text-base font-bold pt-2"
        style="color: var(--sc-text);"
      >
        How Data Is Stored &amp; Transmitted
      </h3>
      <ul class="list-disc pl-5 space-y-1.5">
        <li><strong style="color: var(--sc-text);">Local device storage only:</strong> Contacts, aliases, messages, groups, keys, and settings stay strictly on your device inside an AES-256 encrypted SQLCipher database. In the current Play Store release (<span class="sc-code">v1.1.0</span>), saved media attachments remain inside Android&apos;s private app sandbox with OS file-based encryption and no cloud backups (Vault-key local media encryption is arriving in <span class="sc-code">v1.2</span>).</li>
        <li><strong style="color: var(--sc-text);">Key protection:</strong> Your database encryption key is wrapped using your vault Password and 6-character Quick PIN via PBKDF2-HMAC-SHA256 and AES-256-GCM. If you opt in, an additional hardware-backed Android Keystore biometric slot (<span class="sc-code">BIOMETRIC_STRONG</span>, OFF by default) wraps the key and auto-invalidates whenever device biometrics change.</li>
        <li><strong style="color: var(--sc-text);">Screen security:</strong> Screenshot blocking (<span class="sc-code">FLAG_SECURE</span>) and a Recent Apps privacy shield are enabled by default to prevent OS snapshots and casual captures on your device.</li>
        <li><strong style="color: var(--sc-text);">No Android cloud backups:</strong> Android Auto Backup and device-to-device data extraction are disabled.</li>
        <li><strong style="color: var(--sc-text);">Direct Tor v3 routing:</strong> Encrypted messages and attachments travel directly peer-to-peer over Tor v3 onion services between mutually authorized devices.</li>
        <li><strong style="color: var(--sc-text);">Media privacy:</strong> Photos are resized and stripped of EXIF/GPS metadata prior to encryption.</li>
        <li><strong style="color: var(--sc-text);">External links:</strong> No link previews or thumbnails are auto-fetched. Opening any web link requires explicit confirmation and launches outside Tor in your device browser.</li>
      </ul>

      <h3
        class="text-base font-bold pt-2"
        style="color: var(--sc-text);"
      >
        Security Boundaries &amp; Known Limitations (v1.1.0)
      </h3>
      <p>
        No messaging app can guarantee complete untraceability. For the current Play Store Closed Testing release
        (<span class="sc-code">v1.1.0</span>), please note: Scytalo cannot protect against compromised/rooted devices,
        cloud-synced keyboards, or what a recipient photographs or exports; your ISP can see you connect to Tor (no bridges yet)
        and Tor cannot stop nation-state end-to-end traffic correlation; sharing invite tokens out-of-band, opening external links,
        weak passphrases/6-character PINs, and Google Play install metadata can still link identity or activity; saved media files
        in <span class="sc-code">v1.1.0</span> rely on OS sandbox encryption (Vault-key media encryption arrives in
        <span class="sc-code">v1.2</span>) and Tor&apos;s native <span class="sc-code">.onion</span> key
        (<span class="sc-code">scytalo_tor_hs</span>) sits in the app sandbox (wiped on full wipe/duress reset); and the app
        currently uses static <span class="sc-code">X25519</span> without Double Ratchet forward secrecy, post-quantum key exchange,
        or an independent third-party security audit. See
        <NuxtLink
          to="/docs#limitations"
          class="underline"
          style="color: var(--sc-primary);"
        >Security Boundaries &amp; Known Limitations</NuxtLink>
        in the User Guide for full details.
      </p>

      <h3
        class="text-base font-bold pt-2"
        style="color: var(--sc-text);"
      >
        Device Permissions
      </h3>
      <ul class="list-disc pl-5 space-y-1.5">
        <li><strong style="color: var(--sc-text);">Internet (<span class="sc-code">INTERNET</span>):</strong> Used solely to bootstrap Tor and route encrypted peer-to-peer traffic.</li>
        <li><strong style="color: var(--sc-text);">Camera (<span class="sc-code">CAMERA</span>, optional):</strong> Used only when you choose to scan a friend&apos;s invite QR code or take a photo.</li>
        <li><strong style="color: var(--sc-text);">Microphone (<span class="sc-code">RECORD_AUDIO</span>, optional):</strong> Used only when you choose to record a voice note.</li>
        <li><strong style="color: var(--sc-text);">Biometric (<span class="sc-code">USE_BIOMETRIC</span>, optional):</strong> Normal permission used only if you enable Fingerprint / Biometric Unlock in Vault Security. Scytalo never accesses biometric templates; verification stays strictly inside Android Keystore.</li>
      </ul>
      <p>Scytalo never accesses your contacts, location, SMS, call logs, or phone state.</p>

      <h3
        class="text-base font-bold pt-2"
        style="color: var(--sc-text);"
      >
        Data Retention &amp; Deletion
      </h3>
      <p>
        You may delete individual messages, clear chat history, delete contacts, leave and delete groups,
        or permanently destroy everything via <strong style="color: var(--sc-text);">Settings &rarr; Wipe Identity &amp; Data Forever</strong>.
        Clearing app storage or uninstalling Scytalo also permanently destroys all local keys and encrypted data.
        Because no server copies exist, erased data cannot be recovered.
      </p>

      <h3
        class="text-base font-bold pt-2"
        style="color: var(--sc-text);"
      >
        Child Safety Standards &amp; Contact
      </h3>
      <p>
        Our dedicated Child Safety Standards (CSAE / CSAM Policy) are published at
        <NuxtLink
          to="/child-safety"
          class="underline"
          style="color: var(--sc-primary);"
        >{{ SCYTALO_CONFIG.childSafetyUrl }}</NuxtLink>.
        For privacy inquiries or legal correspondence, contact
        <a
          :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
          class="underline"
          style="color: var(--sc-primary);"
        >{{ SCYTALO_CONFIG.contactEmail }}</a>.
      </p>
    </section>
  </div>
</template>
