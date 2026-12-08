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
                                        <path
                                            d="M12 21s-6.2-4.35-9.1-8.1C1.1 10.6 1.4 7.3 3.8 5.5c2-1.5 4.7-1.1 6.3.7L12 8.3l1.9-2.1c1.6-1.8 4.3-2.2 6.3-.7 2.4 1.8 2.7 5.1.9 7.4C18.2 16.65 12 21 12 21z"
                                        />
                                    </svg>
                                </span>
                            </div>

                            <article
                                class="love-card relative min-w-0 flex-1 rounded-2xl bg-[rgba(255,252,247,0.96)] px-5 py-5 text-ink sm:px-7 sm:py-6"
                            >
                            <span
                                class="love-card-arrow absolute left-[-7px] top-7 h-3.5 w-3.5 rotate-45 bg-[rgba(255,252,247,0.96)]"
                                aria-hidden="true"
                            />
                            <p
                                v-for="(paragraph, p) in item.paragraphs"
                                :key="p"
                                class="font-display text-[15px] leading-relaxed text-burgundy/90 sm:text-base"
                                :class="p > 0 ? 'mt-4' : ''"
                            >
                                {{ paragraph }}
                            </p>
                            </article>
                        </li>
                    </Reveal>
                </ol>
            </div>
        </div>
    </section>
</template>