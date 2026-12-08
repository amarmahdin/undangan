<script setup>
import { ref } from 'vue'
import Reveal from './Reveal.vue'

defineProps({
  gifts: { type: Object, required: true },
})
</script>