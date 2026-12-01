<script setup lang="ts">
/**
 * Numbers slide: stores live on the builder and sales through builder stores
 * (left), and one column chart of monthly sales (right). Imaginary figures for
 * the presentation.
 *
 * Chart follows the dataviz rules: one series, so no legend (the caption names
 * it); the month that matters (November) in the accent, earlier months in a
 * neutral; columns with a 4px rounded top, square at the baseline (wider than
 * the usual 24px cap, by request, so they read on a projector); hairline grid;
 * only the first and latest values labelled, the axis carries the rest; a
 * hidden table for screen readers; native hover titles.
 * The figures sit in one purple card with the brand's amber ring.
 *
 * On slide enter the columns grow from the baseline and the figures count up.
 * Print/export, overview thumbnails and reduced motion show the final values.
 */
import { ref } from 'vue'
import { animate, stagger } from 'motion'
import { onSlideEnter, onSlideLeave, useNav, useSlideContext } from '@slidev/client'

// monthly sales through builder stores, in $K
// real months are not a straight line: a slow August, a back-to-school spike
// in September, a dip in October, then Black Friday in November
const months = [
  { month: 'Jun', value: 18.4 },
  { month: 'Jul', value: 41.2 },
  { month: 'Aug', value: 36.5 },
  { month: 'Sep', value: 94.7 },
  { month: 'Oct', value: 82.3 },
  { month: 'Nov', value: 171.9 },
]
const MAX = 200
const ticks = [0, 50, 100, 150, 200]
const last = months.length - 1
const STORES = 36
const TOTAL = months.reduce((sum, m) => sum + m.value, 0) // 445.0

const stores = ref(STORES)
const total = ref(TOTAL)
const root = ref<HTMLElement>()

const { isPrintMode } = useNav()
const { $renderContext } = useSlideContext()

let running: { stop: () => void }[] = []
function stopAll() {
  running.forEach(a => a.stop())
  running = []
}

function play() {
  const el = root.value
  if (!el || isPrintMode.value || $renderContext.value !== 'slide')
    return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    return
  stopAll()
  const bars = el.querySelectorAll<HTMLElement>('.bar')
  const vals = el.querySelectorAll<HTMLElement>('.val')
  bars.forEach((b) => { b.style.transform = 'scaleY(0)' })
  vals.forEach((v) => { v.style.opacity = '0' })
  stores.value = 0
  total.value = 0

  const ease = [0.22, 0.61, 0.36, 1] as const
  running.push(
    animate(bars, { scaleY: [0, 1] }, { duration: 0.7, delay: stagger(0.12, { startDelay: 0.3 }), ease }),
    animate(vals, { opacity: [0, 1] }, { duration: 0.3, delay: stagger(0.6, { startDelay: 1.1 }) }),
    animate(0, STORES, { duration: 1.2, delay: 0.2, ease, onUpdate: (v: number) => { stores.value = v } }),
    animate(0, TOTAL, { duration: 1.6, delay: 0.3, ease, onUpdate: (v: number) => { total.value = v } }),
  )
}

onSlideEnter(play)
onSlideLeave(() => {
  stopAll()
  stores.value = STORES
  total.value = TOTAL
})

const money = (k: number) => `$${Math.round(k)}K`
</script>

<template>
  <div ref="root" class="nums">
    <div class="card">
      <span class="ring" aria-hidden="true" />
      <div class="stat">
        <p class="label">Stores live on the builder</p>
        <p class="fig">{{ Math.round(stores) }}</p>
        <p class="chg">Up from 4 in June</p>
      </div>
      <div class="stat">
        <p class="label">Sales through builder stores</p>
        <p class="fig">{{ money(total) }}</p>
        <p class="chg">Since launch in June</p>
      </div>
    </div>

    <figure class="chart">
      <figcaption>Monthly sales through builder stores, 2026</figcaption>
      <div class="plot" aria-hidden="true">
        <div v-for="t in ticks" :key="t" class="tick" :style="{ bottom: `${(t / MAX) * 100}%` }">
          <span>{{ t ? `$${t}K` : '$0' }}</span>
        </div>
        <div class="cols">
          <div v-for="(d, i) in months" :key="d.month" class="col" :title="`${d.month}: ${money(d.value)}`">
            <span
              v-if="i === 0 || i === last"
              class="val"
              :class="{ now: i === last }"
              :style="{ bottom: `calc(${(d.value / MAX) * 100}% + 6px)` }"
            ><small v-if="i === last">Black Friday</small>{{ money(d.value) }}</span>
            <span class="bar" :class="{ now: i === last }" :style="{ height: `${(d.value / MAX) * 100}%` }" />
          </div>
        </div>
      </div>
      <div class="months" aria-hidden="true">
        <span v-for="d in months" :key="d.month">{{ d.month }}</span>
      </div>

      <table class="sr-only">
        <caption>Monthly sales through builder stores, 2026</caption>
        <tr v-for="d in months" :key="d.month"><th>{{ d.month }}</th><td>{{ money(d.value) }}</td></tr>
      </table>
    </figure>
  </div>
</template>

<style scoped>
.nums { display: grid; grid-template-columns: 1fr 1.9fr; gap: 56px; align-items: stretch; }

/* figures, in one purple card with the brand's amber ring */
.card {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 28px;
  padding: 28px 28px 32px;
  border-radius: 16px;
  background: var(--aio-purple);
  color: #fff;
  overflow: hidden;
}
.ring { position: absolute; top: -62px; right: -62px; width: 132px; height: 132px; border-radius: 50%; box-shadow: inset 0 0 0 18px var(--aio-amber); }
.stat { position: relative; }
.stat + .stat { padding-top: 24px; border-top: 1px solid rgba(255, 255, 255, 0.25); }
.label { margin: 0; font-size: 0.85rem; font-weight: 600; color: #fff; }
.fig {
  margin: 6px 0 0;
  font-size: 3.6rem;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -0.02em;
  font-variant-numeric: tabular-nums;
}
.chg { margin: 8px 0 0; font-size: 0.9rem; color: rgba(255, 255, 255, 0.9); }

/* chart */
.chart { margin: 0; display: flex; flex-direction: column; }
figcaption { margin: 0 0 16px; font-size: 0.95rem; font-weight: 600; color: var(--aio-ink); }
.plot { position: relative; flex: 1; min-height: 15rem; margin-left: 3rem; }
.tick { position: absolute; left: 0; right: 0; height: 0; border-top: 1px solid rgba(58, 58, 58, 0.1); }
.tick span {
  position: absolute;
  right: calc(100% + 10px);
  top: -0.5em;
  font-size: 0.6rem;
  line-height: 1;
  color: var(--aio-muted);
  font-variant-numeric: tabular-nums;
}
.tick:first-child { border-top-color: rgba(58, 58, 58, 0.35); }
.cols { position: absolute; inset: 0; display: grid; grid-template-columns: repeat(6, 1fr); }
.col { position: relative; }
.bar {
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 56px;
  margin-left: -28px;
  border-radius: 6px 6px 0 0;
  background: #9e98a1;
  transform-origin: bottom center;
}
.bar.now { background: var(--aio-purple); }
.val {
  position: absolute;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 0.7rem;
  font-weight: 600;
  color: var(--aio-muted);
  font-variant-numeric: tabular-nums;
}
.val.now { color: var(--aio-ink); font-size: 0.85rem; }
.val small { display: block; font-size: 0.6rem; font-weight: 400; color: var(--aio-muted); }
.months { display: grid; grid-template-columns: repeat(6, 1fr); margin: 8px 0 0 3rem; }
.months span { text-align: center; font-size: 0.7rem; color: var(--aio-muted); }

.sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
</style>
