<template>
  <div
    ref="root"
    class="wc-diagram-layers"
    :class="{ 'wc-diagram-layers--static': !interactive }"
    @click="handleClick"
    @keydown="handleKeydown"
    @focusin="handleFocusIn"
    @focusout="handleFocusOut"
    @pointerdown="handlePointerDown"
  >
    <!-- Layer 1: background artwork (non-interactive raster, language-neutral) -->
    <img
      class="wc-layer wc-layer--background"
      :src="backgroundSrc"
      alt="Illustrated diagram of the water cycle showing the major pools and fluxes of water on Earth."
      draggable="false"
      @load="handleBackgroundLoad"
    >

    <!-- Layer 2: arrows (non-interactive, decorative, language-neutral).
         Rendered inline so arrows tagged [data-arrow-term] can be hidden per
         version. -->
    <ArrowsSvg
      class="wc-layer wc-layer--arrows"
      aria-hidden="true"
      focusable="false"
    />

    <!-- Layer 3: interactive labels. vite-svg-loader renders this inline as
         real DOM so we can attach click/keyboard handlers to [data-term].
         :key forces a re-render (and re-application of a11y attributes) when
         the language changes, once a language-specific SVG is provided. -->
    <component
      :is="activeLabelsSvg"
      :key="language"
      class="wc-layer wc-layer--labels"
    />

    <!-- Keyboard focus ring for the focused label cluster. Drawn as an overlay
         because browsers don't reliably outline SVG groups, and one label can
         be several elements. Positioned in % of the diagram so it follows
         zoom and resize. -->
    <div
      v-if="focusRing"
      class="wc-focus-ring"
      aria-hidden="true"
      :style="focusRing"
    />
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, nextTick } from 'vue'
import LabelsSvgEn from '@/assets/images/WCD_all_labels.svg?component'
// When the Spanish labels SVG is available, import it here and wire it into
// `activeLabelsSvg` below:
//   import LabelsSvgEs from '@/assets/images/WCD_all_labels_es.svg?component'
const backgroundSrc = 'https://dfi09q69oy2jm.cloudfront.net/visualizations/images/WCD_image_background.png'
import ArrowsSvg from '@/assets/images/WCD_all_arrows.svg?component'
import terms from '@/assets/text/terms.json'

const props = defineProps({
  // Current app language ('en' | 'es'). Drives which definitions are shown and
  // (eventually) which labels SVG is rendered.
  language: {
    type: String,
    default: 'en'
  },
  // Audience level ('beginner' | 'advanced'). Picks the definition text and,
  // for beginner, hides labels flagged advancedOnly in terms.json.
  level: {
    type: String,
    default: 'advanced'
  },
  // Id of the currently selected term (owned by the parent). Drives which
  // cluster is highlighted, so selection state and the side panel stay in sync.
  selectedId: {
    type: String,
    default: null
  },
  // When false the labels are part of a static image: no click-to-open
  // definitions, no tab stops, and no pointer cursor.
  interactive: {
    type: Boolean,
    default: true
  }
})

// Emits the selected term so the parent can populate the side panel. A second
// click on the same label (or a click on empty diagram space) emits a
// deselect. 'label-focus' passes the screen rect of a label that just got
// keyboard focus, so the parent can pan it into view when zoomed in.
const emit = defineEmits(['term-select', 'term-deselect', 'label-focus'])

const root = ref(null)

// Select the labels SVG for the active language. Until a Spanish SVG exists we
// render the English artwork for both languages (definitions still localize via
// the `language` prop). To enable Spanish labels, import LabelsSvgEs above and
// return it for 'es' here.
const activeLabelsSvg = computed(() => {
  switch (props.language) {
    // case 'es': return LabelsSvgEs
    default: return LabelsSvgEn
  }
})

// Sentence-case the main label to match the diagram ("Precipitation", not
// "Precipitation Over Land"); the qualifier keeps its lowercase JSON text.
function capitalizeFirst(text) {
  return text ? text.charAt(0).toUpperCase() + text.slice(1) : ''
}

function labelFor(termId) {
  const entry = terms[termId]
  return capitalizeFirst(entry?.label ?? termId)
}

function qualifierFor(termId) {
  return terms[termId]?.qualifier ?? ''
}

function titleFor(termId) {
  return [labelFor(termId), qualifierFor(termId)].filter(Boolean).join(', ')
}

function definitionFor(termId) {
  const entry = terms[termId]
  return entry?.definitions?.[props.language]?.[props.level] ?? ''
}

// Accessible name for a label button. It names the action and says whether
// the term is a pool or a flux, which sighted users read from the label style
// (boxed vs. italic). The definition itself is only read once the panel opens.
// e.g. "Define groundwater, water cycle pool", "Define lakes (fresh), water cycle pool"
function accessibleNameFor(termId) {
  const entry = terms[termId]
  const label = entry?.label ?? termId
  const name = entry?.qualifier ? `${label} (${entry.qualifier})` : label
  const kind = ['pool', 'flux'].includes(entry?.type) ? `, water cycle ${entry.type}` : ''
  return `Define ${name}${kind}`
}

// --- Version (beginner/advanced) visibility ---------------------------------
// The beginner version hides terms flagged `advancedOnly` in terms.json, along
// with their arrows ([data-arrow-term] in the arrows SVG) and pool background
// boxes ([data-box-term] in the labels SVG). The static (non-interactive)
// diagram has no Version control, so it always shows the full advanced set.
const HIDDEN_CLASS = 'is-hidden'
const FLUX_CLASS = 'wc-label--flux'
const POOL_CLASS = 'wc-label--pool'
const QUALIFIER_CLASS = 'wc-label__qualifier'

// The print diagram sets every label in lowercase. The SVG export keeps the
// capitals, so lowercase the text here, which also survives a re-export.
function lowercaseLabelText(labelEl) {
  labelEl.querySelectorAll('tspan').forEach((tspan) => {
    const lower = tspan.textContent.toLowerCase()
    if (tspan.textContent !== lower) tspan.textContent = lower
  })
}

// Pool sublabels ("fresh", "over land", "deep water zone") are their own
// <text> lines. Find them by matching the term's qualifier rather than by
// Illustrator's generated class names, which change with each export.
function markQualifierLines(labelEl) {
  const qualifier = terms[labelEl.getAttribute('data-term')]?.qualifier?.trim().toLowerCase()
  labelEl.querySelectorAll('text').forEach((text) => {
    const isQualifier = Boolean(qualifier) && text.textContent.trim().toLowerCase() === qualifier
    text.classList.toggle(QUALIFIER_CLASS, isQualifier)
  })
}
const showAdvancedLabels = computed(() => !props.interactive || props.level !== 'beginner')

function isTermVisible(termId) {
  return showAdvancedLabels.value || !terms[termId]?.advancedOnly
}

// Arrows and boxes carry a space-separated term list (one human-use arrow can
// serve several uses); they stay visible while any of their terms is visible.
function applyArtworkVisibility() {
  const tagged = root.value?.querySelectorAll('[data-arrow-term], [data-box-term]') ?? []
  tagged.forEach((el) => {
    const termIds = (el.getAttribute('data-arrow-term') ?? el.getAttribute('data-box-term')).split(/\s+/)
    el.classList.toggle(HIDDEN_CLASS, !termIds.some(isTermVisible))
  })
}

// A click on a pool's background box counts as a click on the label inside it.
function labelElFromTarget(target) {
  if (!(target instanceof Element)) return null
  const box = target.closest('[data-box-term]')
  return box ? labelForBox.get(box) ?? null : target.closest('[data-term]')
}

// --- Pool boxes -------------------------------------------------------------
// Each pool label sits on a background box ([data-box-term]). The two are
// linked so the box is clickable and the keyboard focus ring traces the box.
let labelForBox = new Map()
let boxForLabel = new Map()

// Bounding box in the labels SVG's own coordinates. Assumes no rotation, which
// holds for this artwork (translate and uniform scale only).
function svgRect(el) {
  const b = el.getBBox()
  const m = el.getCTM()
  return { x: b.x * m.a + m.e, y: b.y * m.d + m.f, width: b.width * m.a, height: b.height * m.d }
}

function centerOf(r) {
  return { x: r.x + r.width / 2, y: r.y + r.height / 2 }
}

function contains(r, p) {
  return p.x > r.x && p.x < r.x + r.width && p.y > r.y && p.y < r.y + r.height
}

// Label groups of the box's term whose center is inside the box.
function labelsInBox(box) {
  const termId = box.getAttribute('data-box-term')
  const r = svgRect(box)
  return [...root.value.querySelectorAll(`[data-term="${CSS.escape(termId)}"]`)]
    .filter((el) => contains(r, centerOf(svgRect(el))))
}

// Center pool labels in their boxes. The SVG positions text for Univers, which
// isn't loaded, so with the browser's fallback font the labels drift off
// center. Anchoring each line at the box's horizontal center works for any
// font; the vertical offset is measured. Safe to re-run.
function centerPoolLabels() {
  root.value?.querySelectorAll('[data-box-term]').forEach((box) => {
    if (box.classList.contains(HIDDEN_CLASS)) return
    const boxRect = svgRect(box)
    const texts = labelsInBox(box).flatMap((el) => [...el.querySelectorAll('text')])
    if (!texts.length) return
    const center = centerOf(boxRect)
    texts.forEach((text) => {
      text.setAttribute('text-anchor', 'middle')
      text.querySelectorAll('tspan').forEach((tspan) => {
        tspan.setAttribute('x', '0')
        // xml:space="preserve" keeps trailing spaces, which would skew centering.
        tspan.textContent = tspan.textContent.trim()
      })
      const m = text.parentNode.getCTM()
      const translate = text.transform.baseVal.consolidate()?.matrix
      text.setAttribute('transform', `translate(${(center.x - m.e) / m.a} ${translate?.f ?? 0})`)
    })
    const rects = texts.map(svgRect)
    const top = Math.min(...rects.map((r) => r.y))
    const bottom = Math.max(...rects.map((r) => r.y + r.height))
    const dy = center.y - (top + bottom) / 2
    texts.forEach((text) => {
      const m = text.parentNode.getCTM()
      const { e, f } = text.transform.baseVal.consolidate().matrix
      text.setAttribute('transform', `translate(${e} ${f + dy / m.d})`)
    })
  })
}

// Link each visible box to the label button inside it.
function linkBoxes(primaries) {
  labelForBox = new Map()
  boxForLabel = new Map()
  root.value?.querySelectorAll('[data-box-term]').forEach((box) => {
    box.style.cursor = ''
    if (!props.interactive || box.classList.contains(HIDDEN_CLASS)) return
    const inside = new Set(labelsInBox(box))
    const label = primaries.find((el) => clusterFor(el).some((member) => inside.has(member)))
    if (!label) return
    labelForBox.set(box, label)
    boxForLabel.set(label, box)
    box.style.cursor = 'pointer'
  })
}

// --- Label clusters ---------------------------------------------------------
// One visual label is often several [data-term] elements: a main label and a
// qualifier on separate lines ("Wetlands" / "fresh"), plus white-halo
// duplicates stacked underneath. Elements that share a term and sit next to
// each other are treated as one cluster so they highlight and take keyboard
// focus as a single unit. The same term can also appear in distant places
// (e.g. two "Groundwater" labels); those stay separate clusters.

// Two rects are "adjacent" if the gap between them is under ~3/4 of a line.
function rectsAdjacent(a, b) {
  const tolerance = 0.75 * Math.min(a.height, b.height)
  const dx = Math.max(0, Math.max(a.left, b.left) - Math.min(a.right, b.right))
  const dy = Math.max(0, Math.max(a.top, b.top) - Math.min(a.bottom, b.bottom))
  return dx <= tolerance && dy <= tolerance
}

// All same-term elements transitively adjacent to `labelEl`, in DOM order.
function clusterFor(labelEl) {
  const termId = labelEl.getAttribute('data-term')
  const candidates = [...(root.value?.querySelectorAll(`[data-term="${CSS.escape(termId)}"]`) ?? [])]
  const rects = new Map(candidates.map((el) => [el, el.getBoundingClientRect()]))
  const cluster = new Set([labelEl])
  let grew = true
  while (grew) {
    grew = false
    for (const el of candidates) {
      if (cluster.has(el)) continue
      if ([...cluster].some((member) => rectsAdjacent(rects.get(member), rects.get(el)))) {
        cluster.add(el)
        grew = true
      }
    }
  }
  return candidates.filter((el) => cluster.has(el))
}

// --- Selection highlight ----------------------------------------------------
const ACTIVE_CLASS = 'is-active'
// id of the definition panel in TermPanel.vue, for aria-controls on labels
const TERM_PANEL_ID = 'term-panel'
let activeCluster = []
// The label copy the user picked. Some terms appear twice on the diagram
// (e.g. Groundwater), and only the copy that was clicked should be highlighted.
let selectedLabelEl = null

function clearHighlight() {
  activeCluster.forEach((el) => el.classList.remove(ACTIVE_CLASS))
  activeCluster = []
}

// Highlight the selected label: the copy the user picked if it's still on the
// page, otherwise the first copy of the term. Also marks which label's
// definition is open for screen readers.
function highlightTerm(termId) {
  clearHighlight()
  const picked = selectedLabelEl?.isConnected && selectedLabelEl.getAttribute('data-term') === termId
  const anchor = picked ? selectedLabelEl : termId && root.value?.querySelector(`[data-term="${CSS.escape(termId)}"]`)
  if (anchor) {
    activeCluster = clusterFor(anchor)
    activeCluster.forEach((el) => el.classList.add(ACTIVE_CLASS))
  }
  tabOrder.forEach((el) => el.setAttribute('aria-expanded', String(activeCluster.includes(el))))
}

// Toggle selection: clicking the already-selected label closes the panel.
function selectLabel(labelEl) {
  if (!props.interactive) return
  const termId = labelEl.getAttribute('data-term')
  if (!termId) return

  if (termId === props.selectedId) {
    // The other copy of an already-selected term moves the highlight to it;
    // the highlighted copy itself closes the panel.
    if (!activeCluster.includes(labelEl)) {
      selectedLabelEl = labelEl
      highlightTerm(termId)
      return
    }
    emit('term-deselect')
    return
  }

  const definition = definitionFor(termId)
  if (!definition) {
    emit('term-deselect')
    return
  }

  selectedLabelEl = labelEl
  emit('term-select', {
    id: termId,
    title: titleFor(termId),
    label: labelFor(termId),
    qualifier: qualifierFor(termId),
    definition
  })
}

function handleClick(event) {
  const labelEl = labelElFromTarget(event.target)
  if (labelEl) {
    selectLabel(labelEl)
    return
  }
  // Click on empty diagram space clears the current selection.
  if (props.selectedId) emit('term-deselect')
}

function handleKeydown(event) {
  // Escape on a label closes the open panel; focus stays on the label.
  if (event.key === 'Escape' && props.selectedId && labelElFromTarget(event.target)) {
    event.preventDefault()
    emit('term-deselect')
    return
  }
  if (event.key === 'Tab') {
    moveFocusInReadingOrder(event)
    return
  }
  if (event.key !== 'Enter' && event.key !== ' ' && event.key !== 'Spacebar') return
  const labelEl = labelElFromTarget(event.target)
  if (!labelEl) return
  event.preventDefault()
  selectLabel(labelEl)
}

// --- Tab order -----------------------------------------------------------------
// The SVG's element order follows Illustrator's layers, not screen position, so
// labels are tabbed in reading order instead: rows top to bottom, then left to
// right. Only one label is a Tab stop at a time (roving tabindex), so Tab enters
// the diagram once, steps through the labels, and leaves after the last one.
// Positive tabindex values would reorder the rest of the page too.
let tabOrder = []
// Tops within this fraction of the diagram width (about one line of label text)
// count as the same row.
const ROW_TOLERANCE = 0.015

// Screen rect of a label: its pool box if it has one, else its text cluster.
function clusterBox(el) {
  const box = boxForLabel.get(el)
  if (box) return box.getBoundingClientRect()
  const rects = clusterFor(el).map((member) => member.getBoundingClientRect())
  return {
    left: Math.min(...rects.map((r) => r.left)),
    top: Math.min(...rects.map((r) => r.top)),
    right: Math.max(...rects.map((r) => r.right)),
    bottom: Math.max(...rects.map((r) => r.bottom))
  }
}

function readingOrder(elements) {
  const tolerance = (root.value?.getBoundingClientRect().width ?? 0) * ROW_TOLERANCE
  const rows = []
  elements
    .map((el) => ({ el, box: clusterBox(el) }))
    .sort((a, b) => a.box.top - b.box.top)
    .forEach((item) => {
      const row = rows.find((r) => Math.abs(r[0].box.top - item.box.top) <= tolerance)
      row ? row.push(item) : rows.push([item])
    })
  return rows.flatMap((row) => row.sort((a, b) => a.box.left - b.box.left).map((item) => item.el))
}

function setTabStop(target) {
  tabOrder.forEach((el) => el.setAttribute('tabindex', el === target ? '0' : '-1'))
}

// Past either end, the browser's default Tab moves focus out of the diagram.
function moveFocusInReadingOrder(event) {
  const index = tabOrder.indexOf(labelElFromTarget(event.target))
  const next = index < 0 ? null : tabOrder[index + (event.shiftKey ? -1 : 1)]
  if (!next) return
  event.preventDefault()
  setTabStop(next)
  // The parent pans the label into view (see 'label-focus'); a native scroll
  // here would shift the diagram inside its clipped container instead.
  next.focus({ preventScroll: true })
}

// Move focus back to the label that opened the panel, so closing the panel
// from inside it (X button or Escape) doesn't drop focus to the top of the
// page. The picked copy may be a halo or qualifier line, so use the label
// button of its cluster; fall back to the first label for the term.
function focusLabel(termId) {
  const picked = selectedLabelEl?.isConnected && selectedLabelEl.getAttribute('data-term') === termId
    ? tabOrder.find((el) => el === selectedLabelEl || clusterFor(el).includes(selectedLabelEl))
    : null
  const target = picked ?? tabOrder.find((el) => el.getAttribute('data-term') === termId)
  if (!target) return
  setTabStop(target)
  target.focus({ preventScroll: true })
}

defineExpose({ focusLabel })

// --- Keyboard focus ring -----------------------------------------------------
// Covers the focused label's whole cluster (main line, qualifier, halo). Only
// shown for keyboard focus (:focus-visible), not when a label is clicked.
const focusRing = ref(null)

function clearFocusRing() {
  focusRing.value = null
}

// Leaving the diagram resets the Tab stop so the next Tab in starts at the top.
function handleFocusOut(event) {
  clearFocusRing()
  if (!root.value?.contains(event.relatedTarget)) setTabStop(tabOrder[0])
}

// Focus that happens during a mouse/touch press never shows the ring. Browsers
// disagree on whether clicking a focusable SVG element matches :focus-visible,
// so this doesn't rely on that check alone. The flag clears after the press.
let pointerPressed = false

function handlePointerDown() {
  pointerPressed = true
  window.addEventListener('pointerup', () => setTimeout(() => { pointerPressed = false }), { once: true })
}

function handleFocusIn(event) {
  const labelEl = labelElFromTarget(event.target)
  const box = overlayBox(labelEl)
  if (pointerPressed || !labelEl?.matches(':focus-visible') || !box) {
    clearFocusRing()
    return
  }
  // The ring sits inside the zoom transform; divide by the current scale so
  // it stays 3px on screen at any zoom level.
  const rootBox = root.value.getBoundingClientRect()
  const scale = rootBox.width / (root.value.offsetWidth || rootBox.width)
  focusRing.value = { ...box, outlineWidth: `${3 / scale}px`, outlineOffset: `${2 / scale}px` }
  emit('label-focus', clusterBox(labelEl))
}

// Position of a label cluster as % of the diagram, so the overlay follows zoom
// and resize.
function overlayBox(labelEl) {
  const box = root.value?.getBoundingClientRect()
  if (!labelEl || !box?.width) return null
  const { left, top, right, bottom } = clusterBox(labelEl)
  const pct = (value, size) => `${(value / size) * 100}%`
  return {
    left: pct(left - box.left, box.width),
    top: pct(top - box.top, box.height),
    width: pct(right - left, box.width),
    height: pct(bottom - top, box.height)
  }
}

// Make tagged labels keyboard-focusable and screen-reader friendly without
// re-editing the generated SVG. Only the first element of each cluster gets a
// tab stop and accessible name; the rest (qualifier lines, halo duplicates) are
// hidden from assistive tech so each label is announced once. Clustering needs
// real layout, so this re-runs once the background image has sized the
// container, and again whenever the inline SVG re-renders (language switch).
function applyLabelAccessibility() {
  // A version, language, or interactivity change can hide or replace the
  // focused label without a focusout event.
  clearFocusRing()
  tabOrder = []
  applyArtworkVisibility()
  const allLabels = [...(root.value?.querySelectorAll('[data-term]') ?? [])]
  // Beginner version: hide labels flagged advancedOnly in terms.json.
  allLabels.forEach((el) => {
    const termId = el.getAttribute('data-term')
    el.classList.toggle(HIDDEN_CLASS, !isTermVisible(termId))
    // Flux labels are italic, as in the print and web versions of the diagram.
    el.classList.toggle(FLUX_CLASS, terms[termId]?.type === 'flux')
    el.classList.toggle(POOL_CLASS, terms[termId]?.type === 'pool')
    lowercaseLabelText(el)
    markQualifierLines(el)
  })
  centerPoolLabels()
  allLabels
    .filter((el) => el.classList.contains(HIDDEN_CLASS))
    .forEach((el) => {
      el.style.cursor = ''
      el.removeAttribute('tabindex')
      el.removeAttribute('role')
      el.removeAttribute('aria-label')
      el.removeAttribute('aria-expanded')
      el.removeAttribute('aria-controls')
      el.setAttribute('aria-hidden', 'true')
    })
  const labels = allLabels.filter((el) => !el.classList.contains(HIDDEN_CLASS))
  if (!props.interactive) {
    linkBoxes([])
    // Static image: the background <img> alt text describes the diagram, so
    // hide the label layer from assistive tech and remove the tab stops.
    labels.forEach((el) => {
      el.style.cursor = ''
      el.removeAttribute('tabindex')
      el.removeAttribute('role')
      el.removeAttribute('aria-label')
      el.removeAttribute('aria-expanded')
      el.removeAttribute('aria-controls')
      el.setAttribute('aria-hidden', 'true')
    })
    highlightTerm(null)
    return
  }
  const secondary = new Set()
  const primaries = []
  labels.forEach((el) => {
    el.style.cursor = 'pointer'
    if (secondary.has(el)) {
      el.removeAttribute('tabindex')
      el.removeAttribute('role')
      el.removeAttribute('aria-label')
      el.removeAttribute('aria-expanded')
      el.removeAttribute('aria-controls')
      el.setAttribute('aria-hidden', 'true')
      return
    }
    clusterFor(el).forEach((member) => member !== el && secondary.add(member))
    const termId = el.getAttribute('data-term')
    el.removeAttribute('aria-hidden')
    el.setAttribute('tabindex', '-1')
    el.setAttribute('role', 'button')
    el.setAttribute('aria-label', accessibleNameFor(termId))
    el.setAttribute('aria-controls', TERM_PANEL_ID)
    primaries.push(el)
  })
  linkBoxes(primaries)
  tabOrder = readingOrder(primaries)
  setTabStop(tabOrder[0])
  // Re-apply the highlight in case the SVG just re-rendered.
  highlightTerm(props.selectedId)
}

function handleBackgroundLoad() {
  applyLabelAccessibility()
}

onMounted(() => {
  applyLabelAccessibility()
  // Label widths change once the web font arrives, which moves the vertical
  // centering, cluster bounds, and reading order. Measure again then.
  document.fonts?.ready.then(() => root.value && applyLabelAccessibility())
})

// Keep the highlight in sync when the parent changes the selection (e.g. the
// panel's X button clears it).
watch(() => props.selectedId, (id) => highlightTerm(id))

// Re-apply after the SVG re-renders for a new language, or when the version or
// interactivity changes (which labels, boxes, and tab stops are shown).
watch(() => [props.language, props.level, props.interactive], async () => {
  await nextTick()
  applyLabelAccessibility()
})
</script>

<style scoped lang="scss">
/* The background image is in normal flow and drives the component intrinsic
   size (mirrors the original diagram img rules). The container shrink-wraps
   that rendered size so the absolutely-positioned arrows and labels overlay it
   exactly (all three share the same artboard). */
.wc-diagram-layers {
  position: relative;
  display: inline-block;
  max-width: 100%;
  max-height: 100%;
  line-height: 0; /* remove inline-block baseline gap under the image */
}

.wc-layer--background {
  display: block;
  width: auto;
  height: auto;
  max-width: 100%;
  max-height: 100%;
  pointer-events: none;
  user-select: none;
}

.wc-layer--arrows,
.wc-layer--labels {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
}

.wc-layer--arrows {
  object-fit: contain;
  pointer-events: none;
  user-select: none;
  z-index: 2;
}

.wc-layer--labels {
  z-index: 3;
}
.wc-layer--background {
  z-index: 1;
}

.wc-layer--labels :deep([data-term]) {
  transition: opacity 0.1s ease-out;
  /* The exported label text uses fill:none plus stroke (a white halo), so the
     default SVG hit-testing (visiblePainted) only responds on the thin strokes,
     leaving dead zones inside letters and between words. Force the whole label
     area to be clickable. */
  pointer-events: all;
}

.wc-layer--labels :deep([data-term] text),
.wc-layer--labels :deep([data-term] tspan) {
  pointer-events: all;
}

/* All label text uses the site font (loaded in base.css) instead of the
   Univers named in the SVG export, which the site doesn't serve. Light, bold,
   and italic all come from the same Source Sans 3 import. Sizes are SVG user
   units (the artboard is 2736 wide). */
.wc-layer--labels :deep(text) {
  font-family: var(--default-font);
  /* The page sets text-rendering: optimizeLegibility (base.css), which snaps
     glyph spacing to whole pixels. When the diagram is scaled down to phone
     size, that breaks words apart ("gro und water"). Keep exact spacing. */
  text-rendering: geometricPrecision;
}

/* Pool names and sublabels are a bit smaller than the export's 28px and 27px,
   so they keep a margin inside their boxes in Source Sans 3. */
.wc-layer--labels :deep(.wc-label--pool text) {
  font-size: 26px;
}

/* Regular rather than the export's Light (300), which is too faint at this size. */
.wc-layer--labels :deep(.wc-label--pool text.wc-label__qualifier) {
  font-size: 24px;
  font-weight: 400;
}

.wc-layer--labels :deep(.wc-label--flux text) {
  font-style: italic;
}

/* The selected label's cluster gets .is-active, but no visual style is applied
   yet; how to show the selected label is a separate design decision. */

.wc-layer--labels :deep([data-term].is-hidden),
.wc-layer--labels :deep([data-box-term].is-hidden),
.wc-layer--arrows :deep([data-arrow-term].is-hidden) {
  display: none;
}

/* Turn off the browser's own focus outline on labels for every kind of focus.
   Browsers disagree on when a clicked SVG label counts as :focus-visible, so
   some clicks showed it and others didn't. Keyboard focus is shown by the
   .wc-focus-ring overlay instead. */
.wc-layer--labels :deep([data-term]:focus) {
  outline: none;
}

/* Matches the controls' focus style (base.css .button:focus-visible). Width and
   offset are set inline to cancel out the diagram zoom. */
.wc-focus-ring {
  position: absolute;
  z-index: 4;
  outline: 3px solid var(--color-link);
  outline-offset: 2px;
  border-radius: 2px;
  pointer-events: none;
}

/* Static mode: let pointer events fall through to the pan/zoom wrapper. */
.wc-diagram-layers--static .wc-layer--labels :deep([data-term]),
.wc-diagram-layers--static .wc-layer--labels :deep([data-term] text),
.wc-diagram-layers--static .wc-layer--labels :deep([data-term] tspan) {
  pointer-events: none;
}
</style>
