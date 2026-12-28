<script setup lang="ts">
import { SCYTALO_CONFIG } from '~/config/scytalo'

useHead({
  title: 'Child Safety Standards (CSAE) — Scytalo'
})
</script>

<template>
  <div class="space-y-6 max-w-3xl">
    <header
      class="space-y-2 pb-6 border-b"
      style="border-color: var(--sc-border);"
    >
      <h1 class="text-3xl sm:text-4xl font-bold tracking-tight">
        Child Safety Standards (CSAE &amp; CSAM Policy)
      </h1>
      <p
        class="text-sm"
        style="color: var(--sc-subtle);"
      >
        Effective Date: {{ SCYTALO_CONFIG.effectiveDate }} &middot;
        Package ID: <span class="sc-code">{{ SCYTALO_CONFIG.packageId }}</span> &middot;
        Designated Contact:
        <a
          :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
          class="underline"
          style="color: var(--sc-primary);"
        >{{ SCYTALO_CONFIG.contactEmail }}</a>
      </p>
    </header>

    <section
      class="rounded-2xl p-5 border space-y-2"
      style="background-color: var(--sc-success-soft); border-color: var(--sc-success);"
    >
      <h2
        class="text-base font-bold"
        style="color: var(--sc-success);"
      >
        Zero Tolerance Policy
      </h2>
      <p
        class="text-sm leading-relaxed"
        style="color: var(--sc-text);"
      >
        Scytalo maintains strict zero tolerance for Child Sexual Abuse and Exploitation (CSAE) and
        Child Sexual Abuse Material (CSAM). Use of Scytalo for any unlawful purpose, including CSAE
        or CSAM, is strictly prohibited.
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
        Safety by Design
      </h2>
      <ul class="list-disc pl-5 space-y-2">
        <li>
          <strong style="color: var(--sc-text);">Strictly 18+ adults only:</strong>
          Scytalo targets adults (18 and over) on Google Play and requires an explicit 18+ confirmation
          gate before creating a local identity.
        </li>
        <li>
          <strong style="color: var(--sc-text);">Mutual-add only (zero stranger discovery):</strong>
          There is no public feed, global search, user directory, phone-number lookup, or open group
          discovery. Two users can only communicate after mutually exchanging cryptographic invite tokens
          out-of-band. Uninvited requests are rejected locally.
        </li>
        <li>
          <strong style="color: var(--sc-text);">Instant local blocking &amp; erasure:</strong>
          Users can immediately <strong style="color: var(--sc-text);">Block Contact</strong> (silently
          rejecting future pings and messages), <strong style="color: var(--sc-text);">Delete Contact</strong>
          and all local history/media, <strong style="color: var(--sc-text);">Leave &amp; Delete Group</strong>,
          or permanently destroy everything via <strong style="color: var(--sc-text);">Wipe Identity &amp; Data Forever</strong>.
        </li>
      </ul>

      <h2
        class="text-xl font-bold pt-2"
        style="color: var(--sc-text);"
      >
        Reporting &amp; Legal Compliance
      </h2>
      <p>
        Because Scytalo operates with zero servers and end-to-end encryption, the developer cannot inspect
        private messages, monitor communications, or identify anonymous users. If you encounter, suspect,
        or have knowledge of CSAE or CSAM:
      </p>
      <ul class="list-disc pl-5 space-y-2">
        <li>Report it immediately to your local law enforcement authorities.</li>
        <li>
          In the United States, report to the National Center for Missing &amp; Exploited Children (NCMEC) at
          <a
            href="https://www.cybertipline.org"
            target="_blank"
            rel="noopener noreferrer"
            class="underline"
            style="color: var(--sc-primary);"
          >CyberTipline.org</a>.
        </li>
        <li>
          In the EU and internationally, locate a hotline via
          <a
            href="https://www.inhope.org"
            target="_blank"
            rel="noopener noreferrer"
            class="underline"
            style="color: var(--sc-primary);"
          >INHOPE.org</a>.
        </li>
        <li>
          Notify our designated Child Safety &amp; Privacy contact at
          <a
            :href="`mailto:${SCYTALO_CONFIG.contactEmail}`"
            class="underline"
            style="color: var(--sc-primary);"
          >{{ SCYTALO_CONFIG.contactEmail }}</a>.
          We comply with all applicable child safety laws and cooperate with valid law-enforcement requests
          to the fullest extent technically possible within our zero-server architecture.
        </li>
      </ul>

      <p class="pt-2">
        See also our full
        <NuxtLink
          to="/privacy"
          class="underline"
          style="color: var(--sc-primary);"
        >Privacy Policy</NuxtLink>
        and
        <NuxtLink
          to="/docs"
          class="underline"
          style="color: var(--sc-primary);"
        >User Documentation</NuxtLink>.
      </p>
    </section>
  </div>
</template>
