<script setup>
import { ref } from 'vue'
import Reveal from './Reveal.vue'

defineProps({
  gifts: { type: Object, required: true },
  asset: { type: Function, required: true },
})

const copied = ref('')

async function copyNumber(number) {
  const value = String(number).replace(/\s+/g, '')
  try {
    await navigator.clipboard.writeText(value)
    copied.value = value
    window.setTimeout(() => {
        if (copied.value === value) copied.value = ''
    }, 2000)
  } catch {
    copied.value = ''
  }
}

function formatAccount(number) {
  return String(number).replace(/(\d{4})(?=\d)/g, '$1 ').trim()
}
</script>

<template>
  <section class="section-luxury relative px-5 py-16 sm:py-20">
    <div class="relative z-[1] mx-auto max-w-3xl">
      <Reveal from="up">'
        <p class="text-center font-display text-xs tracking-[0.3em] text-gold-deep uppercase">
          Wedding Gift
        </p>
        <h3 class="mt-3 text-center font-display text-2xl tracking-[0.12em] text-burgundy uppercase sm:text-3xl">
          {{ gifts.title }}
        </h3>
        <p class="mx-auto mt-4 max-w-xl text-center text-sm leading-relaxed text-muted sm:text-base">
          {{ gifts.note }}
        </p>
      </Reveal>

      <div class="mt-10 grid gap-4 sm:grid-cols-2">
        <Reveal
          v-for="(account, i) in gifts.accounts"
          :key="`${account.bank}-${account.number}`"
          from="up"
          :delay="80 + i * 100"
        >
          <article class="invite-panel h-full px-5 py-6 text-center sm:px-6">
            <p class="font-display text-xs tracking-[0.28em] text-gold-deep uppercase">
              {{ account.bank }}
            </p>
            <p class="mt-4 font-display text-lg tabular-nums tracking-wide text-burgundy sm:text-xl">
              {{ formatAccount(account.number) }}
            </p>
            <p class="mt-2 text-sm text-muted">a.n. {{ account.name }}</p>
            <button 
              type="button"
              class="mt-5 inline-flex min-h-11 cursor-pointer items-center justify-center rounded-full border border-burgundy/25 bg-burgundy px-6 py-2.5 font-display text-sm tracking-[0.14em] text-champagne uppercase transition duration-200 hover:bg-burgundy-soft focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-burgundy active:scale-[0.98]"
              @click="copyNumber(account.number)"
            >
              {{
                copied === String(account.number).replace(/\s+/g, '')
                  ? 'Tersalin'
                  : 'Salin Rekening'
              }}
            </button>
          </article>
        </Reveal>
      </div>

      <Reveal
        v-if="gifts.qris"
        from="scale"
        :delay="160"
        class="mt-8"
      >
        <div class="invite-panel mx-auto max-w-xs px-6 py-6 text-center">
          <p class="font-display text-xs tracking-[0.28em] text-gold-deep uppercase">
            Scan QRIS
          </p>
          <img
            :src="asset(gifts.qris)"
            alt="QRIS tanda kasih"
            class="mx-auto mt-4 w-full max-w-[220px] rounded-md"
            width="440"
            height="440"
            loading="lazy"
          />
        </div>
      </Reveal>
    </div>
  </section>
</template>