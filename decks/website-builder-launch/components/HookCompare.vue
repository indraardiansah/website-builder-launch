<script setup lang="ts">
/**
 * Hook slide, two browsers side by side. The old way: a "Coming soon" page
 * listing six weeks of work, over a six-week bar. The new way: a real-looking store that builds itself
 * while a clock runs to 5:00.
 *
 * On slide enter one sequence plays: the old bar fills and the list lights up week by week, "Weeks"
 * gets crossed out, then the store assembles and publishes.
 * Print/export, overview thumbnails and reduced motion show the final frame.
 */
import { computed, ref } from 'vue'
import { animate, stagger } from 'motion'
import { onSlideEnter, onSlideLeave, useNav, useSlideContext } from '@slidev/client'

// public files, prefixed with the site's base path (e.g. /website-builder-launch/ on GitHub Pages)
const asset = (file: string) => `${import.meta.env.BASE_URL}${file}`

const oldSteps = ['Find a developer', 'Agree on a design', 'Build the pages', 'Add every product', 'Fix what broke', 'Finally go live']
const categories = [
  { name: 'Appliances', img: asset('cat-appliances.png') },
  { name: 'Furniture', img: asset('cat-furniture.png') },
  { name: 'Mattresses', img: asset('cat-mattresses.png') },
]

const root = ref<HTMLElement>()
const seconds = ref(300)
const week = ref(6)
const published = ref(true)
const { isPrintMode } = useNav()
const { $renderContext } = useSlideContext()

const clock = computed(() => {
  const s = Math.round(seconds.value)
  return `${Math.floor(s / 60)}:${String(s % 60).padStart(2, '0')}`
})

let running: { stop: () => void }[] = []
let timer: ReturnType<typeof setTimeout> | undefined

function stopAll() {
  running.forEach(a => a.stop())
  running = []
  clearTimeout(timer)
}

function play() {
  const el = root.value
  if (!el || isPrintMode.value || $renderContext.value !== 'slide')
    return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    return

  stopAll()
  const q = (s: string) => el.querySelectorAll<HTMLElement>(s)
  const weeks = q('.fill')
  const strike = q('.strike')
  const old = q('.old')
  const blocks = q('.blk')

  // start frame as inline styles: they hold while each animation waits for its delay
  weeks.forEach((w) => { w.style.transform = 'scaleX(0)' })
  strike.forEach((s) => { s.style.transform = 'scaleX(0)' })
  old.forEach((o) => { o.style.opacity = '1' })
  blocks.forEach((b) => { b.style.opacity = '0'; b.style.transform = 'translateY(8px)' })
  seconds.value = 0
  week.value = 1
  published.value = false

  const ease = [0.22, 0.61, 0.36, 1] as const
  const storeAt = 2
  running.push(
    animate(weeks, { scaleX: [0, 1] }, { duration: 0.2, delay: stagger(0.2, { startDelay: 0.2 }), ease: 'linear' }),
    animate(0, 6, { duration: 1.2, delay: 0.2, ease: 'linear', onUpdate: (v: number) => { week.value = Math.min(6, Math.floor(v) + 1) } }),
    animate(strike, { scaleX: [0, 1] }, { duration: 0.35, delay: 1.5, ease }),
    animate(old, { opacity: [1, 0.45] }, { duration: 0.5, delay: 1.8, ease }),
    animate(blocks, { opacity: [0, 1], y: [8, 0] }, { duration: 0.4, delay: stagger(0.3, { startDelay: storeAt }), ease }),
    animate(0, 300, { duration: 1.1, delay: storeAt, ease: 'linear', onUpdate: (v: number) => { seconds.value = v } }),
  )
  timer = setTimeout(() => {
    published.value = true
    running.push(animate(q('.publish'), { scale: [1, 0.94, 1] }, { duration: 0.25, ease }))
  }, (storeAt + 1.2) * 1000)
}

onSlideEnter(play)
onSlideLeave(stopAll)
</script>

<template>
  <div ref="root" class="hook">
    <!-- The old way -->
    <div class="old">
      <div class="word">
        Weeks
        <span class="strike" aria-hidden="true" />
      </div>
      <div class="visual">
        <div class="browser old-site">
          <div class="bar">
            <span class="dots" aria-hidden="true"><i /><i /><i /></span>
            <span class="url">maplehome.store</span>
          </div>
          <div class="soon">
            <p class="soon-h">Coming soon</p>
            <ol class="steps">
              <li v-for="(st, i) in oldSteps" :key="st" class="step" :class="{ done: i < week }">
                <span class="wk">Week {{ i + 1 }}</span>
                <span>{{ st }}</span>
              </li>
            </ol>
          </div>
        </div>
        <div class="quick" role="img" aria-label="Six weeks">
          <span class="weeks"><span v-for="w in 6" :key="w" class="seg"><i class="fill" /></span></span>
          <span class="quick-label">6 weeks</span>
        </div>
      </div>
      <p class="cap">The old way</p>
      <p class="sub">Slow, expensive and painful<br>if you've never built a website</p>
    </div>

    <!-- The new way -->
    <div class="new">
      <div class="word now">5 minutes</div>

      <div class="visual">
      <div class="browser">
        <div class="bar">
          <span class="dots" aria-hidden="true"><i /><i /><i /></span>
          <span class="url">maplehome.store</span>
          <span class="clock">{{ clock }}</span>
          <span class="publish" :class="{ done: published }">{{ published ? 'Published' : 'Publish' }}</span>
        </div>

        <div class="page">
          <div class="blk nav">
            <b class="logo">Maple Home</b>
            <span>Appliances</span><span>Furniture</span><span>Mattresses</span>
            <svg class="cart" viewBox="0 0 24 24" aria-hidden="true">
              <circle cx="8" cy="21" r="1" /><circle cx="19" cy="21" r="1" />
              <path d="M2.05 2.05h2l2.66 12.42a2 2 0 0 0 2 1.58h9.78a2 2 0 0 0 1.95-1.57l1.65-7.43H5.12" />
            </svg>
          </div>

          <div class="blk hero">
            <div class="hero-text">
              <p class="h">Welcome to Maple Home</p>
              <p class="s">Quality appliances for every home</p>
              <span class="cta">Shop now</span>
            </div>
            <img src="/store-hero.png" alt="Fridges, a washing machine, a sofa and a bed">
          </div>

          <div class="blk cats">
            <div v-for="c in categories" :key="c.name" class="cat">
              <img :src="c.img" alt="">
              <span>{{ c.name }}</span>
            </div>
          </div>
        </div>
      </div>
      </div>

      <p class="cap">With the Website Builder</p>
      <p class="sub">Beautifully designed and ready to sell</p>
    </div>
  </div>
</template>

<style scoped>
.hook {
  width: 100%;
  display: grid;
  grid-template-columns: 4fr 7fr;
  grid-template-rows: auto 1fr auto auto;
  column-gap: 56px;
  text-align: left;
}
/* both columns share the rows, so the words and captions line up */
.old, .new { display: grid; grid-row: span 4; grid-template-rows: subgrid; }

/* ---------- words ---------- */
.word {
  position: relative;
  font-size: 3.75rem;
  font-weight: 600;
  line-height: 1.05;
  letter-spacing: -0.02em;
  width: fit-content;
  color: var(--aio-ink);
}
.word.now { color: var(--aio-purple); }
.strike {
  position: absolute;
  left: -0.04em;
  right: -0.04em;
  top: 54%;
  height: 0.08em;
  border-radius: 1em;
  background: var(--aio-ink);
  transform-origin: left center;
}

.cap { font-size: 1.1rem; font-weight: 600; color: var(--aio-ink); margin: 16px 0 0; }
.sub { font-size: 0.85rem; line-height: 1.5; color: var(--aio-muted); margin: 4px 0 0; }

/* ---------- both visuals: a browser over a time bar ---------- */
.visual { display: flex; flex-direction: column; margin-top: 16px; }
.visual .browser { flex: 1; }

/* old way: a site that is still "coming soon" */
.old-site { display: flex; flex-direction: column; }
.soon {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 8px 16px;
}
.soon-h { margin: 0 0 4px; font-size: 0.85rem; font-weight: 600; color: var(--aio-muted); }
.steps { list-style: none; padding: 0; margin: 0; }
/* each week's row lights up as its segment of the bar fills */
.slidev-layout .steps > .step {
  display: grid;
  grid-template-columns: 3.4rem 1fr;
  padding: 2px 0;
  margin: 0;
  border-bottom: 1px solid rgba(58, 58, 58, 0.08);
  font-size: 0.7rem;
  line-height: 1.4;
  color: var(--aio-ink);
  opacity: 0.25;
  transition: opacity 200ms ease-out;
}
.slidev-layout .steps > .step:last-child { border-bottom: 0; }
.slidev-layout .steps > .step.done { opacity: 1; }
.slidev-layout .steps > .step::before { content: none; }
.wk { color: var(--aio-muted); font-variant-numeric: tabular-nums; }

/* the six-week bar under the old site */
.quick { display: flex; align-items: center; gap: 12px; margin-top: 12px; }
.weeks { flex: 1; display: grid; grid-template-columns: repeat(6, 1fr); gap: 2px; }
.seg { position: relative; height: 12px; border-radius: 2px; overflow: hidden; background: rgba(58, 58, 58, 0.06); }
.seg:first-child { border-radius: 6px 2px 2px 6px; }
.seg:last-child { border-radius: 2px 6px 6px 2px; }
.fill { position: absolute; inset: 0; background: #b5b5b5; transform-origin: left center; }
.quick-label { min-width: 3.4rem; font-size: 0.8rem; font-weight: 600; color: var(--aio-muted); font-variant-numeric: tabular-nums; }

/* ---------- new way: the store that builds itself ---------- */
.browser {
  border: 1px solid rgba(58, 58, 58, 0.1);
  border-radius: 12px;
  overflow: hidden;
  background: #fff;
  box-shadow: 0 16px 32px -20px rgba(58, 58, 58, 0.35);
}
.bar {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 32px;
  padding: 0 8px 0 12px;
  background: var(--aio-surface);
  border-bottom: 1px solid rgba(58, 58, 58, 0.08);
  font-size: 0.62rem;
}
.dots { display: flex; gap: 4px; }
.dots i { width: 8px; height: 8px; border-radius: 50%; background: rgba(58, 58, 58, 0.15); }
.url {
  flex: 1;
  margin-left: 4px;
  padding: 2px 10px;
  border-radius: 6px;
  background: #fff;
  color: var(--aio-muted);
}
.clock { color: var(--aio-muted); font-variant-numeric: tabular-nums; min-width: 2rem; text-align: right; }
.publish {
  font-weight: 600;
  color: #fff;
  background: var(--aio-purple);
  padding: 3px 0;
  border-radius: 6px;
  width: 4.4rem;
  text-align: center;
  transition: background-color 200ms ease-out;
}
.publish.done { background: #1f9d55; }

.page { display: flex; flex-direction: column; gap: 8px; padding: 8px 12px 12px; }

.nav { display: flex; align-items: center; gap: 16px; height: 20px; font-size: 0.6rem; color: var(--aio-muted); }
.logo { font-size: 0.7rem; font-weight: 600; color: var(--aio-ink); margin-right: 8px; }
.cart { width: 14px; height: 14px; margin-left: auto; fill: none; stroke: var(--aio-ink); stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }

.hero {
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  align-items: center;
  height: 7.4rem;
  padding: 0 0 0 16px;
  border-radius: 8px;
  background: #0f0f0f;
  overflow: hidden;
}
.hero-text { display: flex; flex-direction: column; align-items: flex-start; }
.hero .h { margin: 0; font-size: 0.9rem; font-weight: 600; line-height: 1.2; color: #fff; }
.hero .s { margin: 4px 0 0; font-size: 0.55rem; color: rgba(255, 255, 255, 0.7); }
.cta {
  margin-top: 8px;
  padding: 3px 10px;
  border-radius: 4px;
  background: var(--aio-amber);
  color: var(--aio-ink);
  font-size: 0.55rem;
  font-weight: 600;
}
.hero img { width: 100%; height: 100%; object-fit: cover; object-position: center; }

.cats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
.cat {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 4px 8px 4px 4px;
  border: 1px solid rgba(58, 58, 58, 0.08);
  border-radius: 8px;
  font-size: 0.62rem;
  font-weight: 600;
  color: var(--aio-ink);
}
.cat img { width: 36px; height: 36px; border-radius: 4px; object-fit: cover; background: var(--aio-surface); }
</style>
