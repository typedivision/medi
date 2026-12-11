<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
  poster: { type: String, default: undefined },
  play: { type: Boolean, default: false },
})

const video = ref(null)

watch(() => props.play, (p) => {
  if (!video.value) return

  if (p) {
    video.value.play()
  } else {
    video.value.pause()
    video.value.currentTime = 0
  }
})

</script>

<template>
  <div class="flex justify-center">
    <video
      ref="video"
      :src="src"
      :poster="poster"
      preload="auto"
      muted
      playsinline
      class="rounded shadow w-4/5"
    />
  </div>
</template>
