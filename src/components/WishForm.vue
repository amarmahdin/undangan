<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import Reveal from './Reveal.vue'
import {
    isFirebaseConfigured,
    submitWish as saveWish,
    subscribeWishes,
} from '../lib/wishes.js'

const props = defineProps({
    asset: { type: Function, required: true },
})

const MAX_MESSAGE = 280
const PAGE_SIZE = 8

const form = reactive({
  name: '',
  attendance: 'hadir',
  message: '',
})

const items = ref([])
const loading = ref(true)
const sending = ref(false)
const status = ref('')
const error = ref('')
const visibleCount = ref(PAGE_SIZE)
const expanded = ref({})
let unsubscribe = null

const attendanceLabel = {
    hadir: 'Insya Allah hadir',
    berhalangan: 'Mohon maaf, berhalangan',
    ragu: 'Masih ragu',
}

const configured = computed(() => isFirebaseConfigured(props.wishes.firebase))
const visibleItems = computed(() => items.value.slice(0, visibleCount.value))
const hasMore = computed(() => items.value.length > visibleCount.value)
const messageLeft = computed(() => MAX_MESSAGE - form.message.length)

function formatTime(value) {
    if (!value?.toDate) return ''
    try {
        return value.toDate().toLocaleString('id-ID', {
            day: 'numeric',
            month: 'short',
            year: 'numeric',
            hour: '2-digit',
            minute: '2-digit',
        })
    } catch {
        return ''
    }
}

function isLong(message = '') {
    return String(message).length > 140 || String(message).split('\n').length > 3
}

function toggleExpand(id) {
    expanded.value = {
        ...expanded.value,
        [id]: !expanded.value[id],
    }
}

function showMore() {
    visibleCount.value += PAGE_SIZE
}

async function submitWish() {
    const name = form.name.trim()
    const message = form.message.trim()
    if (!name || !message) return

    sending.value = true
    status.value = ''
    error.value = ''

    try {
    if (configured.value) {
        await saveWish(props.wishes.firebase, {
        name,
        attendance: form.attendance,
        message,
        })
        form.name = ''
        form.message = ''
        form.attendance = 'hadir'
        visibleCount.value = PAGE_SIZE
        status.value = 'Terima kasih, ucapan Anda sudah tampil di bawah.'
    } else {
        const text = [
        `Assalamu'alaikum, saya *${name}*`,
        `Konfirmasi: ${attendanceLabel[form.attendance] || form.attendance}`,
        '',
        'Ucapan:',
        message,
        ].join('\n')
        const url = `https://wa.me/${props.wishes.whatsapp}?text=${encodeURIComponent(text)}`
        window.open(url, '_blank', 'noopener,noreferrer')
        status.value = 'Membuka WhatsApp...'
    }
    } catch (err) {
    error.value = 'Gagal mengirim ucapan. Coba lagi sebentar.'
    console.error(err)
    } finally {
    sending.value = false
    }
}

onMounted(() => {
    if (!configured.value) {
        loading.value = false
        return
    }

    subscribeWishes(
        props.wishes.firebase,
        (data) => {
            items.value = data
            loading.value = false
        },
        (err) => {
            loading.value = false
            error.value = 'Tidak bisa memuat ucapan. Periksa konfigurasi Firebase.'
            console.error(err)
        },
    ).then((unsub) =>{
        unsubscribe = unsub
    })
})

onBeforeUnmount(() => {
    unsubscribe?.()
})
</script>

<template>
    <section class="burgundy-luxe px-5 py-16 sm:py-20">
        <div class="mx-auto max-w-2xl">
            <Reveal from="up">
                <p class="text-center font-display text-xs tracking-[0.3em] text-gold uppercase">
                    Guestbook
                </p>
                <h3 class="mt-3 text-center font-display text-2xl tracking-[0.12em] text-champagne uppercase sm:text-3xl">
                    {{ wishes.title }}
                </h3>
                <p class="mx-auto mt-4 max-w-xl text-center text-sm leading-relaxed text-champagne/75 sm:text-base">
                    {{ wishes.note }}
                </p>
            </Reveal>

            <Reveal from="up" :delay="120">
                <form
                    class="invite-panel mt-10 space-y-5 px-5 py-8 sm:px-8"
                    @submit.prevent="submitWish"
                >
                    <div>
                        <label
                            for="wish-name"
                            class="block font-display text-xs tracking-[0.18em] text-burgundy uppercase"
                        >
                            Nama
                        </label>
                        <input
                            id="wish-name"
                            v-model="form.name"
                            type="text"
                            required
                            maxlength="80"
                            autocomplete="name"
                            placeholder="Nama lengkap Anda"
                            class="mt-2 w-full rounded-md border border-gold/35 bg-white/80 px-4 py-3 text-ink outline-none transition focus:border-burgundy focus:ring-2 focus:ring-burgundy/15"
                        />
                    </div>

                    <fieldset>
                        <legend class="font-display text-xs tracking-[0.18em] text-burgundy uppercase">
                            Kehadiran
                        </legend>
                        <div class="mt-3 grid gap-2 sm:grid-cols-3">
                            <label
                                v-for="option in [
                                    { value: 'hadir', label: 'Hadir' },
                                    { value: 'berhalangan', label: 'Berhalangan' },
                                    { value: 'ragu', label: 'Masih Ragu' },
                                ]"
                                :key="option.value"
                                class="flex cursor-pointer items-center justify-center rounded-full border px-3 py-2.5 text-sm transition"
                                :class="
                                    form.attendance === option.value
                                    ? 'border-burgundy bg-burgundy text-champagne'
                                    : 'border-gold/35 bg-white/80 text-ink hover:border-burgundy hover:bg-burgundy/10'
                                "
                            >
                                <input
                                    v-model="form.attendance"
                                    type="radio"
                                    class="sr-only"
                                    :value="option.value"
                                />
                                {{ option.label }}
                            </label>
                        </div>
                    </fieldset>
                    <div>
                        <div class="flex items-end justify-between gap-3">
                            <label
                                for="wish-message"
                                class="block font-display text-xs tracking-[0.18em] text-burgundy uppercase"
                            >
                                Ucapan
                            </label>
                            <span class="text-[11px] text-muted">{{ messageLeft }} karakter</span>
                        </div>
                        <textarea
                            id="wish-message"
                            v-model="form.message"
                            required
                            :maxlength="MAX_MESSAGE"
                            rows="4"
                            placeholder="Tulis doa dan ucapan Anda..."
                            class="mt-2 w-full resize-y rounded-md border border-gold/35 bg-white/80 px-4 py-3 text-ink outline-none transition focus:border-burgundy focus:ring-2 focus:ring-burgundy/15"
                        />
                    </div>

                    <button
                        type="submit"
                        class="inline-flex min-h-12 w-full cursor-pointer items-center justify-center rounded-full bg-burgundy px-6 py-3 font-display text-sm tracking-[0.18em] text-champagne uppercase transition duration-200 hover:bg-burgundy-soft focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-burgundy active:scale-[0.99] disabled:cursor-wait disabled:opacity-70"
                        :disabled="sending"
                    >
                        <template v-if="sending">Mengirim...</template>
                        <template v-else-if="configured">Kirim Ucapan</template>
                        <template v-else>Kirim via WhatsApp</template>
                    </button>

                    <p v-if="status" class="text-center text-sm text-burgundy">
                        {{ status }}
                    </p>
                    <p v-if="error" class="text-center text-sm text-burgundy-soft">
                        {{ error }}
                    </p>
                    <p
                        v-if="!configured"
                        class="text-center text-[11px] leading-relaxed text-muted"
                    >
                        Mode sementara: WhatsApp. Setelah Firebase dikonfigurasi, ucapan
                        akan tampil di halaman ini untuk semua tamu.
                    </p>
                </form>
            </Reveal>

            <div v-if="configured" class="mt-10">
                <Reveal from="up">
                    <p class="text-center font-display text-xs tracking-[0.28em] text-gold uppercase">
                        Ucapan Tamu
                        <span v-if="items.length" class="text-champagne/60">
                        ·   {{ items.length }}
                        </span>
                    </p>
                </Reveal>

                <p
                    v-if="loading"
                    class="mt-6 text-center text-sm text-champagne/70"
                >
                    Memuat ucapan...
                </p>

                <p
                    v-else-if="!items.length"
                    class="mt-6 text-center text-sm text-champagne/70"
                >
                    Belum ada ucapan. Jadilah yang pertama.
                </p>

                <div v-else class="mt-6 max-h-[26rem] space-y-3 overflow-y-auto overscroll-contain pr-1">
                    <article
                        v-for="item in visibleItems"
                        :key="item.id"
                        class="rounded-2xl border border-champagne/15 bg-burgundy-deep/35 px-5 py-4 text-champagne"
                    >
                        <div class="flex flex-wrap items-baseline justify-between gap-2">
                            <p class="max-w-[70%] truncate font-display text-lg text-champagne">
                                {{ item.name }}
                            </p>
                            <p class="text-[11px] tracking-wide text-gold/90 uppercase">
                                {{ attendanceLabel[item.attendance] || item.attendance }}
                            </p>
                        </div>
                        <p 
                            class="mt-2 whitespace-pre-wrap break-words text-sm leading-relaxed text-champagne/85"
                            :class="expanded[item.id] || !isLong(item.message) ? '' : 'line-clamp-4'"
                        >
                            {{ item.message }}
                        </p>
                        <button
                            v-if="isLong(item.message)"
                            type="button"
                            class="mt-2 cursor-pointer text-left text-[11px] tracking-wide text-gold uppercase transition hover:text-champagne"
                            @click="toggleExpand(item.id)"
                        >
                            {{ expanded[item.id] ? 'Sembunyikan' : 'Selengkapnya' }}
                        </button>
                        <p
                            v-if="formatTime(item.createdAt)"
                            class="mt-3 text-[11px] text-champagne/50"
                        >
                            {{ formatTime(item.createdAt) }}
                        </p>
                    </article>

                    <div v-if="hasMore" class="sticky bottom-0 bg-gradient-to-t from-burgundy via-burgundy/95 to-transparent pb-1 pt-4 text-center">
                        <button
                            type="button"
                            class="inline-flex min-h-10 cursor-pointer items-center justify-center rounded-full border border-gold/40 bg-burgundy-deep/80 px-5 py-2 font-display text-xs tracking-[0.16em] text-champagne uppercase transition hover:border-gold hover:bg-burgundy-soft"
                            @click="showMore"
                        >
                            Tampilkan lebih banyak
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>