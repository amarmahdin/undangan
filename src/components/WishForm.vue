<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue'
import Reveal from './Reveal.vue'
import {
  isFirebaseConfigured,
  submitWish as saveWish,
  subscribeWishes,
} from '../lib/wishes.js'

</script>