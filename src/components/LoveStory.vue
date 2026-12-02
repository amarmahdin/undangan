<script setup>
import Reveal from './Reveal.vue'
import Ornament from './Ornament.vue'

defineProps({
    story: { type: Object, required: true },
})
</script>

<template>
    <section class="burgundy-luxe px-5 py-16 sm:py-24">
        <div class="mx-auto max-w-2xl">
            <Reveal from="up">
                <p class="text-center font-display text-xs tracking-[0.3em] text-gold uppercase">
                    {{ story.title }}
                </p>
                <h3
                    v-if="story.subtitle"
                    class="mt-3 text-center font-script text-[clamp(2.5rem,8vw,3.5rem)] leading-none text-champagne"
                >
                    {{ story.subtitle }}
                </h3>
                <Ornament class="mx-auto mt-5 w-28 text-gold/80" />
            </Reveal>

            <div class="relative mt-12 pl-2 sm:pl-4">
                <div
                    class="pointer-events-none absolute bottom-4 left-[1.35rem] top-4 w-px bg-gradient-to-b from-gold/70 via-champagne/45 to-gold/20 sm:left-[1.6rem]"
                    aria-hidden="true"
                />

                <ol class="space-y-6 sm:space-y-8">
                    <Reveal
                        v-for="(item, i) in story.items"
                        :key="i"
                        from="soft"
                        :delay="100 + i * 140"
                    >
                        <li class="relative flex gap-4 sm:gap-5">
                            <div class="relative z-[1] mt-5 flex shrink-0 flex-col items-center">
                                <span
                                    class="flex h-9 w-9 items-center justify-center rounded-full border border-gold/50 bg-champagne text-burgundy shadow-[0_8px_20px_rgba(0,0,0,0.18)]"
                                    aria-hidden="true"
                                >
                                    <svg lass="h-4 w-4" viewBox="0 0 24 24" fill="currentColor">

                                    </svg>
                                </span>
                            </div>
                        </li>
                    </Reveal>
                </ol>
            </div>
        </div>
    </section>
</template>