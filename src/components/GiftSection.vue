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
  
}
</script>