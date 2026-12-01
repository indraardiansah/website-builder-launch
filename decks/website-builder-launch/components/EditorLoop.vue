<script setup lang="ts">
/**
 * The Website Builder editor, playing on a loop. Modelled on the real builder:
 * a Layers panel listing the page's body sections with drag handles (reordered
 * with vuedraggable in aio-website-builder's BuilderLayers), the live page
 * preview, and the editing panel for the selected section.
 *
 * Loop: drag "Promotional Banner" up (list and page reorder together), select
 * the Hero and type a new heading in the panel (the page updates as you type),
 * publish, reset.
 * Print/export, overview thumbnails and reduced motion show the edited page.
 */
import { onBeforeUnmount, ref } from 'vue'
import { onSlideEnter, onSlideLeave, useNav, useSlideContext } from '@slidev/client'

// public files, prefixed with the site's base path (e.g. /website-builder-launch/ on GitHub Pages)
const asset = (file: string) => `${import.meta.env.BASE_URL}${file}`

const names: Record<string, string> = {
  hero: 'Hero',
  cats: 'Categories',
  best: 'Best Sellers',
  promo: 'Promotional Banner',
}
const START = ['hero', 'cats', 'best', 'promo']
const MOVED = ['hero', 'promo', 'cats', 'best']
const HEADING_OLD = 'Welcome to Maple Home'
const HEADING_NEW = 'Shop the summer sale'
const categories = [
  { name: 'Appliances', img: asset('cat-appliances.png') },
  { name: 'Furniture', img: asset('cat-furniture.png') },
  { name: 'Mattresses', img: asset('cat-mattresses.png') },
]
const products = [
  { img: asset('cat-appliances.png'), price: '$1,899' },
  { img: asset('cat-furniture.png'), price: '$749' },
  { img: asset('cat-mattresses.png'), price: '$1,099' },
]

// final frame (what export shows)
const order = ref([...MOVED])
const dragging = ref('')
const cursorOn = ref(false)
const selected = ref('hero')
const typing = ref(false)
const heading = ref(HEADING_NEW)
const published = ref(true)

const { isPrintMode } = useNav()
const { $renderContext } = useSlideContext()

let timers: ReturnType<typeof setTimeout>[] = []
const at = (ms: number, fn: () => void) => timers.push(setTimeout(fn, ms))
function stop() {
  timers.forEach(clearTimeout)
  timers = []
}
function showFinal() {
  order.value = [...MOVED]
  dragging.value = ''
  cursorOn.value = false
  selected.value = 'hero'
  typing.value = false
  heading.value = HEADING_NEW
  published.value = true
}

function cycle() {
  order.value = [...START]
  dragging.value = ''
  cursorOn.value = false
  selected.value = 'promo'
  typing.value = false
  heading.value = HEADING_OLD
  published.value = false
  // 1 · drag the banner up
  at(500, () => { cursorOn.value = true })
  at(1000, () => { dragging.value = 'promo' })
  at(1500, () => { order.value = [...MOVED] })
  at(2300, () => { dragging.value = ''; cursorOn.value = false })
  // 2 · select the hero and type a new heading in the panel
  at(2900, () => { selected.value = 'hero' })
  at(3300, () => { typing.value = true; heading.value = '' })
  HEADING_NEW.split('').forEach((_, i) => at(3600 + i * 55, () => { heading.value = HEADING_NEW.slice(0, i + 1) }))
  at(3600 + HEADING_NEW.length * 55 + 300, () => { typing.value = false })
  // 3 · publish
  at(5900, () => { published.value = true })
  // loop
  at(8400, cycle)
}

function start() {
  if (isPrintMode.value || $renderContext.value !== 'slide')
    return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    return
  stop()
  cycle()
}

onSlideEnter(start)
onSlideLeave(() => {
  stop()
  showFinal()
})
onBeforeUnmount(stop)
</script>

<template>
  <div class="ed" aria-label="Website Builder editor: drag a section to reorder the page, edit the heading, publish">
    <!-- top bar -->
    <div class="top">
      <b class="store">Maple Home</b>
      <span class="status">{{ published ? 'Live' : 'Draft' }}</span>
      <span class="devices" aria-hidden="true">
        <svg viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="13" rx="2" /><path d="M8 21h8M12 17v4" /></svg>
        <svg viewBox="0 0 24 24"><rect x="5" y="2" width="14" height="20" rx="2" /></svg>
        <svg viewBox="0 0 24 24"><rect x="7" y="3" width="10" height="18" rx="2" /></svg>
      </span>
      <span class="publish" :class="{ done: published }">{{ published ? 'Published' : 'Publish' }}</span>
    </div>

    <div class="main">
      <!-- layers panel -->
      <div class="layers">
        <p class="group">Sections</p>
        <TransitionGroup name="mv" tag="ul" class="rows">
          <li
            v-for="key in order"
            :key="key"
            class="row"
            :class="{ lifted: dragging === key, sel: selected === key && !dragging }"
          >
            <svg class="grip" viewBox="0 0 24 24" aria-hidden="true">
              <circle cx="9" cy="6" r="1.5" /><circle cx="15" cy="6" r="1.5" />
              <circle cx="9" cy="12" r="1.5" /><circle cx="15" cy="12" r="1.5" />
              <circle cx="9" cy="18" r="1.5" /><circle cx="15" cy="18" r="1.5" />
            </svg>
            {{ names[key] }}
            <svg v-if="key === 'promo'" class="cursor" :class="{ on: cursorOn }" viewBox="0 0 24 24" aria-hidden="true">
              <path d="M5 3l14 8-6.5 1.5L9 19z" />
            </svg>
          </li>
        </TransitionGroup>
        <p class="add">+ Add section</p>
      </div>

      <!-- live page preview -->
      <TransitionGroup name="mv" tag="div" class="canvas">
        <div v-for="key in order" :key="key" class="blk" :class="[key, { sel: selected === key && !dragging, lifted: dragging === key }]">
          <template v-if="key === 'hero'">
            <div class="hero-text">
              <p class="h">{{ heading || ' ' }}</p>
              <span class="cta">Shop now</span>
            </div>
            <img src="/store-hero.png" alt="">
          </template>
          <template v-else-if="key === 'cats'">
            <div v-for="c in categories" :key="c.name" class="cat"><img :src="c.img" alt=""><span>{{ c.name }}</span></div>
          </template>
          <template v-else-if="key === 'best'">
            <p class="label">Best sellers</p>
            <div class="prods">
              <div v-for="p in products" :key="p.price" class="prod"><img :src="p.img" alt=""><span>{{ p.price }}</span></div>
            </div>
          </template>
          <template v-else>
            Summer sale, up to 20% off
          </template>
        </div>
      </TransitionGroup>

      <!-- editing panel for the selected section -->
      <div class="panel">
        <p class="editing">Editing</p>
        <p class="sec">{{ names[selected] }}</p>
        <template v-if="selected === 'hero'">
          <p class="field">Heading</p>
          <div class="input" :class="{ focus: typing }">{{ heading }}<i v-if="typing" class="caret" /></div>
          <p class="field">Button label</p>
          <div class="input">Shop now</div>
          <p class="field">Image</p>
          <img class="thumb" src="/store-hero.png" alt="">
        </template>
        <template v-else>
          <p class="field">Text</p>
          <div class="input">Summer sale, up to 20% off</div>
          <p class="field">Background</p>
          <div class="input swatch"><i />Amber</div>
        </template>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ed {
  display: flex;
  flex-direction: column;
  border: 1px solid rgba(58, 58, 58, 0.1);
  border-radius: 14px;
  overflow: hidden;
  background: #fff;
  box-shadow: 0 24px 48px -28px rgba(58, 58, 58, 0.45);
  text-align: left;
}

/* top bar */
.top {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 40px;
  padding: 0 16px;
  border-bottom: 1px solid rgba(58, 58, 58, 0.08);
  font-size: 0.7rem;
}
.store { font-weight: 600; color: var(--aio-ink); }
.status { padding: 2px 8px; border-radius: 4px; background: var(--aio-surface); color: var(--aio-muted); }
.devices { display: flex; gap: 8px; margin-left: auto; margin-right: 8px; color: var(--aio-muted); }
.devices svg { width: 14px; height: 14px; fill: none; stroke: currentColor; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.publish {
  width: 5.2rem;
  padding: 4px 0;
  border-radius: 6px;
  background: var(--aio-purple);
  color: #fff;
  font-weight: 600;
  text-align: center;
  transition: background-color 200ms ease-out;
}
.publish.done { background: #1f9d55; }

.main { flex: 1; display: grid; grid-template-columns: 9.2rem 1fr 9.4rem; min-height: 0; }

/* layers */
.layers { padding: 12px 8px; border-right: 1px solid rgba(58, 58, 58, 0.08); background: #fcfcfc; }
.group { margin: 0 0 8px 6px; font-size: 0.62rem; font-weight: 600; color: var(--aio-muted); }
.rows { position: relative; margin: 0; padding: 0; list-style: none; }
.slidev-layout .rows > .row {
  position: relative;
  display: flex;
  align-items: center;
  gap: 6px;
  margin: 0 0 4px;
  padding: 7px 6px 7px 2px;
  border: 1px solid transparent;
  border-radius: 8px;
  font-size: 0.66rem;
  color: var(--aio-ink);
  white-space: nowrap;
  transition: background-color 200ms ease-out, border-color 200ms ease-out, box-shadow 200ms ease-out;
}
.slidev-layout .rows > .row::before { content: none; }
.slidev-layout .rows > .row.sel { background: var(--aio-purple-tint); color: var(--aio-purple); }
.slidev-layout .rows > .row.lifted {
  z-index: 1;
  background: #fff;
  border-color: var(--aio-purple);
  box-shadow: 0 8px 16px -8px rgba(58, 58, 58, 0.45);
}
.grip { flex: none; width: 14px; height: 14px; fill: var(--aio-muted); opacity: 0.7; }
/* on the drag handle, where you grab a section in the builder */
.cursor {
  position: absolute;
  left: 9px;
  top: 14px;
  width: 16px;
  height: 16px;
  fill: var(--aio-ink);
  stroke: #fff;
  stroke-width: 1.5;
  stroke-linejoin: round;
  opacity: 0;
  transition: opacity 200ms ease-out;
}
.cursor.on { opacity: 1; }
.add { margin: 8px 0 0 6px; font-size: 0.62rem; font-weight: 600; color: var(--aio-purple); }

/* page preview */
.canvas { position: relative; display: flex; flex-direction: column; gap: 8px; padding: 12px; background: var(--aio-surface); overflow: hidden; }
.blk {
  position: relative;
  flex: none;
  border-radius: 8px;
  background: #fff;
  outline: 2px solid transparent;
  outline-offset: 2px;
  transition: outline-color 200ms ease-out, box-shadow 200ms ease-out;
}
.blk.sel, .blk.lifted { outline-color: var(--aio-purple); }
.blk.lifted { z-index: 1; box-shadow: 0 8px 16px -8px rgba(58, 58, 58, 0.45); }

.hero {
  display: grid;
  grid-template-columns: 1fr 1.1fr;
  align-items: center;
  height: 5.6rem;
  padding-left: 12px;
  background: #0f0f0f;
  overflow: hidden;
}
.hero-text { display: flex; flex-direction: column; align-items: flex-start; gap: 8px; }
.hero .h { margin: 0; font-size: 0.75rem; font-weight: 600; line-height: 1.2; color: #fff; }
.cta { padding: 2px 8px; border-radius: 4px; background: #f5b400; color: var(--aio-ink); font-size: 0.52rem; font-weight: 600; }
.hero img { width: 100%; height: 100%; object-fit: cover; }

.cats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; padding: 6px; }
.cat { display: flex; flex-direction: column; align-items: center; gap: 3px; font-size: 0.52rem; font-weight: 600; color: var(--aio-ink); }
.cat img { width: 26px; height: 26px; border-radius: 4px; object-fit: cover; background: var(--aio-surface); }

.best { padding: 8px; }
.label { margin: 0 0 6px; font-size: 0.58rem; font-weight: 600; color: var(--aio-ink); }
.prods { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
.prod { display: flex; flex-direction: column; gap: 2px; font-size: 0.52rem; color: var(--aio-ink); font-variant-numeric: tabular-nums; }
.prod img { width: 100%; height: 36px; border-radius: 4px; object-fit: cover; background: var(--aio-surface); }

.promo { padding: 9px 12px; background: #f5b400; font-size: 0.62rem; font-weight: 600; color: var(--aio-ink); text-align: center; }

/* editing panel */
.panel { padding: 12px; border-left: 1px solid rgba(58, 58, 58, 0.08); }
.editing { margin: 0; font-size: 0.55rem; color: var(--aio-muted); }
.sec { margin: 0 0 10px; font-size: 0.78rem; font-weight: 600; color: var(--aio-ink); }
.field { margin: 10px 0 4px; font-size: 0.58rem; color: var(--aio-muted); }
.input {
  min-height: 1.9em;
  padding: 5px 8px;
  border: 1px solid rgba(58, 58, 58, 0.15);
  border-radius: 6px;
  font-size: 0.65rem;
  color: var(--aio-ink);
  white-space: nowrap;
  overflow: hidden;
  transition: border-color 200ms ease-out, box-shadow 200ms ease-out;
}
.input.focus { border-color: var(--aio-purple); box-shadow: 0 0 0 3px var(--aio-purple-tint); }
.caret { display: inline-block; width: 1px; height: 0.95em; margin-left: 1px; vertical-align: -0.12em; background: var(--aio-ink); }
.swatch { display: flex; align-items: center; gap: 6px; }
.swatch i { width: 12px; height: 12px; border-radius: 3px; background: #f5b400; }
.thumb { width: 100%; height: 40px; border-radius: 6px; object-fit: cover; }

/* reorder: rows and page blocks slide to their new place */
.mv-move { transition: transform 600ms cubic-bezier(0.22, 0.61, 0.36, 1); }

@media (prefers-reduced-motion: reduce) {
  .mv-move { transition: none; }
}
</style>
