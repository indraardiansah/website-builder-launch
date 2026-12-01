<script setup lang="ts">
/**
 * The brand ribbon: the cover's purple swoosh, amber arc and blue dot,
 * carried through every slide.
 *
 * The purple swoosh is one wire. Each slide gives it a pose in that slide's
 * free top-right corner; on a slide change the wire bends from one pose into
 * the next, staying high so it never crosses the content. The amber arcs and
 * blue dots stay in place: arcs retract into the slide edge and draw back out,
 * dots shrink and grow. Export shows each slide's final shapes.
 *
 * shortcut: poses and shapes are keyed by slide number (1 = cover ... 6 = end)
 * and placed around each slide's content; if slides are added or reordered,
 * update `poses` and the decor groups below.
 */
import { computed, ref, watch } from 'vue'
import { animate } from 'motion'
import { injectLocal } from '@vueuse/core'

// Slidev's context key (injectionSlidevContext); in export each slide provides its own nav
const ctx = injectLocal<any>('$$slidev-context', null)
const page = computed(() => ctx?.nav?.currentPage ?? 1)

// Every pose is M + three cubic segments, so any two poses blend point by point.
const poses: { d: string, w: number }[] = [
  /* 1 cover   */ { d: 'M1600,-60 C1575,110 1500,320 1560,385 C1615,445 1690,385 1770,315 C1880,220 1990,80 2060,-80', w: 104 },
  /* 2 hook    */ { d: 'M1500,-80 C1490,60 1500,180 1590,210 C1680,240 1760,170 1850,90 C1910,40 1960,-20 2010,-80', w: 64 },
  /* 3 product */ { d: 'M1100,-80 C1120,40 1180,120 1280,128 C1400,138 1500,60 1600,20 C1700,-20 1800,-50 2000,-80', w: 56 },
  /* 4 results */ { d: 'M1620,-80 C1610,50 1630,160 1715,180 C1795,198 1850,150 1900,100 C1950,50 1990,-10 2030,-80', w: 60 },
  /* 5 wrap-up */ { d: 'M1680,-80 C1670,50 1690,150 1770,168 C1840,184 1880,140 1920,100 C1960,60 1990,0 2030,-80', w: 60 },
  /* 6 end     */ { d: 'M1535,-60 C1515,80 1465,235 1530,282 C1590,325 1705,235 1850,120 C1920,65 1980,20 2060,-40', w: 104 },
]
const poseAt = (p: number) => poses[Math.min(Math.max(p, 1), poses.length) - 1]
const nums = (d: string) => d.match(/-?\d+(?:\.\d+)?/g)!.map(Number)
function toPath(n: number[]) {
  let d = `M${n[0]},${n[1]}`
  for (let i = 2; i < n.length; i += 6)
    d += ` C${n[i]},${n[i + 1]} ${n[i + 2]},${n[i + 3]} ${n[i + 4]},${n[i + 5]}`
  return d
}

const points = ref(nums(poseAt(page.value).d))
const width = ref(poseAt(page.value).w)
const wire = computed(() => toPath(points.value))

let running: { stop: () => void } | undefined
watch(page, (to) => {
  const from = points.value.slice()
  const target = nums(poseAt(to).d)
  const w0 = width.value
  const w1 = poseAt(to).w
  running?.stop()
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    points.value = target
    width.value = w1
    return
  }
  // bend through a point above both poses (y = the higher of the two, lifted), so the wire rises, never dips
  const lift = from.map((v, i) => (i % 2 ? Math.min(v, target[i]) - 40 : (v + target[i]) / 2))
  running = animate(0, 1, {
    duration: 0.9,
    ease: [0.22, 0.61, 0.36, 1],
    onUpdate: (t: number) => {
      points.value = from.map((v, i) => (1 - t) ** 2 * v + 2 * t * (1 - t) * lift[i] + t * t * target[i])
      width.value = w0 + (w1 - w0) * t
    },
  })
})
</script>

<template>
  <svg class="ribbon" viewBox="0 0 1920 1080" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
    <g fill="none" stroke-linecap="round" stroke-linejoin="round">
      <!-- amber and blue shapes, one group per slide. Every amber path starts at the
           slide edge, so it draws out from the edge and retracts back into it. -->
      <g class="decor" :class="{ on: page === 1 }">
        <path class="arc" pathLength="1" d="M1990,618 C1815,612 1725,640 1672,712" stroke="var(--aio-amber)" stroke-width="100" />
        <circle class="dot" cx="1492" cy="889" r="90" fill="var(--aio-blue)" />
      </g>
      <g class="decor" :class="{ on: page === 2 }">
        <circle class="dot" cx="1700" cy="70" r="20" fill="var(--aio-blue)" />
      </g>
      <g class="decor" :class="{ on: page === 3 }">
        <path class="arc" pathLength="1" d="M-40,820 C90,800 210,840 270,930" stroke="var(--aio-amber)" stroke-width="64" />
        <circle class="dot" cx="1020" cy="70" r="18" fill="var(--aio-blue)" />
      </g>
      <g class="decor" :class="{ on: page === 4 }">
        <circle class="dot" cx="1820" cy="70" r="18" fill="var(--aio-blue)" />
      </g>
      <g class="decor" :class="{ on: page === 5 }">
        <circle class="dot" cx="1830" cy="66" r="18" fill="var(--aio-blue)" />
      </g>
      <g class="decor" :class="{ on: page === 6 }">
        <!-- the end slide's ring, drawn from its hidden left side -->
        <path class="arc" pathLength="1" d="M-20,330 A150,150 0 1,1 -20,630 A150,150 0 1,1 -20,330" stroke="var(--aio-amber)" stroke-width="92" />
        <circle class="dot" cx="934" cy="1085" r="92" fill="var(--aio-blue)" />
      </g>

      <!-- the purple wire -->
      <path :d="wire" stroke="var(--aio-purple)" :stroke-width="width" />
    </g>
  </svg>
</template>

<style scoped>
.ribbon {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}
/* leaving: arcs retract into their edge, dots shrink; arriving: arcs draw out, dots grow */
.decor { opacity: 0; transition: opacity 150ms linear 300ms; }
.decor.on { opacity: 1; transition: opacity 150ms linear 300ms; }
.arc {
  stroke-dasharray: 1 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 300ms cubic-bezier(0.55, 0, 0.75, 0.4);
}
.on .arc {
  stroke-dashoffset: 0;
  transition: stroke-dashoffset 800ms cubic-bezier(0.22, 0.61, 0.36, 1) 350ms;
}
.dot {
  transform-box: fill-box;
  transform-origin: center;
  transform: scale(0);
  transition: transform 250ms cubic-bezier(0.55, 0, 0.75, 0.4);
}
.on .dot {
  transform: scale(1);
  transition: transform 600ms cubic-bezier(0.22, 0.61, 0.36, 1) 550ms;
}
@media (prefers-reduced-motion: reduce) {
  .decor, .decor.on, .arc, .on .arc, .dot, .on .dot { transition: none; }
}
</style>
