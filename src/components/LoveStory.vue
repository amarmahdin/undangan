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

            </Reveal>
        </div>
    </section>
</template>