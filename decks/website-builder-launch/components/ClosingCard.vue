<script setup lang="ts">
/**
 * Closing card: the callback to the hook ("From weeks to 5 minutes") in the
 * brand's purple card, with the three wins along its bottom.
 * On slide enter "weeks" gets crossed out, then "to 5 minutes" appears.
 * Print/export, overview thumbnails and reduced motion show the final card.
 */
import { ref } from 'vue'
import { animate } from 'motion'
import { onSlideEnter, onSlideLeave, useNav, useSlideContext } from '@slidev/client'

const wins = [
  { value: '5 min', label: 'to go live' },
  { value: '36', label: 'stores live' },
  { value: '$445K', label: 'in sales' },
]

const root = ref<HTMLElement>()
const { isPrintMode } = useNav()
const { $renderContext } = useSlideContext()
let running: { stop: () => void }[] = []

function play() {
  const el = root.value
  if (!el || isPrintMode.value || $renderContext.value !== 'slide')
    return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    return
  running.forEach(a => a.stop())
  const strike = el.querySelector<HTMLElement>('.strike')!
  const now = el.querySelector<HTMLElement>('.now')!
  strike.style.transform = 'scaleX(0)'
  now.style.opacity = '0'
  const ease = [0.22, 0.61, 0.36, 1] as const
  running = [
    animate(strike, { scaleX: [0, 1] }, { duration: 0.4, delay: 0.9, ease }),
    animate(now, { opacity: [0, 1], y: [8, 0] }, { duration: 0.45, delay: 1.4, ease }),
  ]
}

onSlideEnter(play)
onSlideLeave(() => running.forEach(a => a.stop()))
</script>

<template>
  <div ref="root" class="closing-card">
    <span class="ring" aria-hidden="true" />
    <p class="line">
      <span class="from">From <span class="old">weeks<i class="strike" aria-hidden="true" /></span></span>
      <span class="now">to 5 minutes</span>
    </p>
    <div class="wins">
      <div v-for="w in wins" :key="w.value">
        <b>{{ w.value }}</b>
        <span>{{ w.label }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.closing-card {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 36px 32px 28px;
  border-radius: 16px;
  background: var(--aio-purple);
  color: #fff;
  overflow: hidden;
}
.ring { position: absolute; top: -62px; right: -62px; width: 132px; height: 132px; border-radius: 50%; box-shadow: inset 0 0 0 18px var(--aio-amber); }

/* the callback sits in the middle of the card, the wins along its bottom */
.line { position: relative; margin: auto 0; display: flex; flex-direction: column; gap: 4px; }
.from { font-size: 1.8rem; font-weight: 600; line-height: 1.2; color: rgba(255, 255, 255, 0.75); }
.old { position: relative; display: inline-block; }
.strike {
  position: absolute;
  left: -0.04em;
  right: -0.04em;
  top: 55%;
  height: 0.08em;
  border-radius: 1em;
  background: #fff;
  transform-origin: left center;
}
.now { display: block; font-size: 3.3rem; font-weight: 700; line-height: 1.05; letter-spacing: -0.02em; }

.wins {
  position: relative;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  padding-top: 16px;
  border-top: 1px solid rgba(255, 255, 255, 0.3);
}
.wins div { display: flex; flex-direction: column; }
.wins b { font-size: 1.25rem; font-weight: 700; line-height: 1.1; font-variant-numeric: tabular-nums; }
.wins span { margin-top: 2px; font-size: 0.7rem; color: rgba(255, 255, 255, 0.9); }
</style>
