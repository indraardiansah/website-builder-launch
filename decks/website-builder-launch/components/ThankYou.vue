<script setup lang="ts">
/**
 * Closing "Thank You!": each line rises into place letter by letter from
 * behind a hidden edge, "Thank" first, then "You!". One entrance, no bounce.
 * Print/export, overview thumbnails and reduced motion show the still title.
 */
import { ref } from 'vue'
import { animate, stagger } from 'motion'
import { onSlideEnter, onSlideLeave, useNav, useSlideContext } from '@slidev/client'

const lines = ['Thank', 'You!']

const root = ref<HTMLElement>()
const { isPrintMode } = useNav()
const { $renderContext } = useSlideContext()
let running: { stop: () => void } | undefined

function play() {
  const el = root.value
  if (!el || isPrintMode.value || $renderContext.value !== 'slide')
    return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    return
  running?.stop()
  const letters = el.querySelectorAll<HTMLElement>('.ch')
  letters.forEach((l) => { l.style.transform = 'translateY(110%)' })
  running = animate(letters, { y: ['110%', '0%'] }, {
    duration: 0.7,
    delay: stagger(0.045, { startDelay: 0.35 }),
    ease: [0.22, 0.61, 0.36, 1],
  })
}

onSlideEnter(play)
onSlideLeave(() => running?.stop())
</script>

<template>
  <h1 ref="root" class="thanks" aria-label="Thank you!">
    <span v-for="line in lines" :key="line" class="line" aria-hidden="true">
      <span v-for="(c, i) in line" :key="i" class="ch">{{ c }}</span>
    </span>
  </h1>
</template>

<style scoped>
.thanks { margin: 0 0 -0.4rem auto; }
/* each line is a window the letters rise into */
.line { display: block; overflow: hidden; padding: 0.06em 0.02em; margin: -0.06em -0.02em; }
.ch { display: inline-block; }
</style>
