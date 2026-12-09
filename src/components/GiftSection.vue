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
      <Reveal from="up">

      </Reveal>
    </div>
  </section>
</template>