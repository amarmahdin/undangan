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
                >
                    
                </h3>
            </Reveal>
        </div>
    </section>
</template>