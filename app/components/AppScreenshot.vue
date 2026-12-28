<script setup lang="ts">
const props = withDefaults(
  defineProps<{
    src: string
    alt: string
    caption?: string
    variant?: 'phone' | 'tablet'
    eager?: boolean
  }>(),
  {
    caption: undefined,
    variant: 'phone',
    eager: false
  }
)

const isOpen = ref(false)

function open() {
  isOpen.value = true
}

function close() {
  isOpen.value = false
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && isOpen.value) {
    close()
  }
}

onMounted(() => {
  window.addEventListener('keydown', onKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <figure class="m-0 flex flex-col items-center">
    <button
      type="button"
      class="group relative block p-0 bg-transparent border-0 cursor-zoom-in focus:outline-none focus-visible:ring-2"
      :class="props.variant === 'tablet' ? 'w-full max-w-4xl' : 'w-full max-w-[270px]'"
      :aria-label="`Enlarge screenshot: ${props.alt}`"
      @click="open"
    >
      <span
        class="block overflow-hidden border shadow-xl transition-transform duration-200 group-hover:scale-[1.015]"
        :class="props.variant === 'tablet' ? 'rounded-2xl' : 'rounded-[1.65rem]'"
        style="background-color: var(--sc-card); border-color: var(--sc-border);"
      >
        <img
          :src="props.src"
          :alt="props.alt"
          :loading="props.eager ? 'eager' : 'lazy'"
          decoding="async"
          class="block w-full h-auto"
        >
      </span>
      <span
        class="pointer-events-none absolute right-2.5 bottom-2.5 inline-flex items-center gap-1 px-2 py-1 rounded-full text-[11px] font-semibold opacity-0 group-hover:opacity-100 transition-opacity"
        style="background-color: rgba(11, 15, 20, 0.82); color: #F1F5F9; border: 1px solid rgba(255,255,255,0.14);"
      >
        Zoom
      </span>
    </button>

    <figcaption
      v-if="props.caption"
      class="mt-2.5 text-xs text-center max-w-md leading-relaxed"
      style="color: var(--sc-subtle);"
    >
      {{ props.caption }}
    </figcaption>

    <Teleport to="body">
      <div
        v-if="isOpen"
        class="fixed inset-0 z-50 flex items-center justify-center p-4 sm:p-8"
        style="background-color: rgba(6, 8, 12, 0.88); backdrop-filter: blur(6px);"
        role="dialog"
        aria-modal="true"
        :aria-label="props.alt"
        @click.self="close"
      >
        <button
          type="button"
          class="absolute top-4 right-4 px-3 py-1.5 rounded-full text-sm font-semibold border cursor-pointer"
          style="background-color: #141A22; border-color: #232C38; color: #F1F5F9;"
          aria-label="Close preview"
          @click="close"
        >
          Close
        </button>
        <img
          :src="props.src"
          :alt="props.alt"
          class="max-h-[88vh] max-w-[92vw] w-auto h-auto rounded-2xl border shadow-2xl"
          style="border-color: #232C38;"
        >
      </div>
    </Teleport>
  </figure>
</template>
