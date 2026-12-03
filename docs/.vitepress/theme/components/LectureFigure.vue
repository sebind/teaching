<template>
  <figure class="lecture-fig-card" :class="{ 'is-tall': tall }">
    <div class="lecture-fig-stage" :class="{ 'dual-stage': !!src2 }">
      <div
        class="lecture-fig-frame"
        :style="{ maxWidth: src2 ? '48.5%' : maxWidth }"
        role="button"
        tabindex="0"
        :aria-label="`Enlarge ${alt || caption || 'figure'}`"
        @click="openZoom(0)"
        @keydown.enter.prevent="openZoom(0)"
        @keydown.space.prevent="openZoom(0)"
      >
        <img
          :src="resolvedSrc"
          :alt="alt || caption || 'Course diagram figure'"
          loading="lazy"
          decoding="async"
          class="lecture-fig-img"
        />
        <span class="zoom-hint" aria-hidden="true">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="7" />
            <path d="M21 21l-4.35-4.35" />
            <path d="M11 8v6M8 11h6" />
          </svg>
          Inspect
        </span>
      </div>

      <div
        v-if="src2"
        class="lecture-fig-frame"
        :style="{ maxWidth: '48.5%' }"
        role="button"
        tabindex="0"
        :aria-label="`Enlarge ${alt2 || caption || 'companion figure'}`"
        @click="openZoom(1)"
        @keydown.enter.prevent="openZoom(1)"
        @keydown.space.prevent="openZoom(1)"
      >
        <img
          :src="resolvedSrc2"
          :alt="alt2 || caption || 'Course companion figure'"
          loading="lazy"
          decoding="async"
          class="lecture-fig-img"
        />
        <span class="zoom-hint" aria-hidden="true">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="7" />
            <path d="M21 21l-4.35-4.35" />
            <path d="M11 8v6M8 11h6" />
          </svg>
          Inspect
        </span>
      </div>
    </div>

    <figcaption v-if="caption || slide" class="lecture-fig-caption">
      <div class="lecture-fig-meta">
        <span class="lecture-fig-badge">{{ cleanBadge }}</span>
        <span v-if="slide" class="lecture-fig-slide">{{ slide }}</span>
        <span v-if="isVector" class="lecture-fig-hd-pill" title="Resolution-independent crisp vector graphic">HD Vector</span>
      </div>
      <span v-if="caption" class="lecture-fig-text">{{ caption }}</span>
    </figcaption>

    <Teleport v-if="isMounted && isOpen" to="body">
      <div class="lecture-lightbox" role="dialog" aria-modal="true" :aria-label="activeAlt" @click="closeZoom">
        <!-- Floating Top Toolbar -->
        <div class="lightbox-toolbar" @click.stop>
          <div class="lightbox-toolbar-group">
            <button type="button" class="lb-btn" @click="adjustZoom(-0.25)" :disabled="zoomScale <= 0.75" title="Zoom out (-)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M5 12h14"/></svg>
            </button>
            <button type="button" class="lb-zoom-readout" @click="resetView" title="Reset zoom (0)">
              {{ Math.round(zoomScale * 100) }}%
            </button>
            <button type="button" class="lb-btn" @click="adjustZoom(0.25)" :disabled="zoomScale >= 3.5" title="Zoom in (+)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M12 5v14M5 12h14"/></svg>
            </button>
            <button type="button" class="lb-btn lb-text-btn" @click="setZoom(1)" :class="{ active: zoomScale === 1 }">Fit</button>
            <button type="button" class="lb-btn lb-text-btn" @click="setZoom(1.75)" :class="{ active: zoomScale === 1.75 }">1.75×</button>
            <button type="button" class="lb-btn lb-text-btn" @click="setZoom(2.5)" :class="{ active: zoomScale === 2.5 }">2.5×</button>
          </div>

          <div v-if="src2" class="lightbox-toolbar-group">
            <button type="button" class="lb-btn lb-text-btn" :class="{ active: activeIndex === 0 }" @click="switchImage(0)">Panel 1</button>
            <button type="button" class="lb-btn lb-text-btn" :class="{ active: activeIndex === 1 }" @click="switchImage(1)">Panel 2</button>
          </div>

          <div class="lightbox-toolbar-group">
            <a :href="activeSrc" target="_blank" rel="noopener" class="lb-btn lb-text-btn" title="Open full figure in new tab">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/>
                <polyline points="15 3 21 3 21 9"/>
                <line x1="10" y1="14" x2="21" y2="3"/>
              </svg>
              Open
            </a>
            <button type="button" class="lb-btn lb-close-btn" @click="closeZoom" aria-label="Close zoomed figure">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>
              Close
            </button>
          </div>
        </div>

        <!-- Zoomable & Pannable Stage -->
        <div
          class="lightbox-stage"
          :class="{ 'is-zoomed': zoomScale > 1, 'is-dragging': isDragging }"
          @click.stop
          @wheel.prevent="onWheel"
          @pointerdown="onPointerDown"
          @pointermove="onPointerMove"
          @pointerup="onPointerUp"
          @pointercancel="onPointerUp"
          @dblclick="toggleDoubleClickZoom"
        >
          <img
            :src="activeSrc"
            :alt="activeAlt"
            class="lightbox-img"
            draggable="false"
            :style="{
              transform: `translate(${panX}px, ${panY}px) scale(${zoomScale})`
            }"
          />
        </div>

        <!-- Caption Footer -->
        <div v-if="caption || slide" class="lightbox-footer" @click.stop>
          <p class="lightbox-caption">
            {{ caption }}
            <span v-if="slide" class="lightbox-slide-tag">{{ slide }}</span>
          </p>
          <span class="lightbox-hint">Scroll or double-click to zoom · Drag to pan · Esc to close</span>
        </div>
      </div>
    </Teleport>
  </figure>
</template>

<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted } from 'vue';
import { withBase } from 'vitepress';

const props = withDefaults(defineProps<{
  src: string;
  alt?: string;
  src2?: string;
  alt2?: string;
  caption?: string;
  slide?: string;
  badge?: string;
  maxWidth?: string;
  tall?: boolean;
}>(), {
  alt: '',
  src2: '',
  alt2: '',
  caption: '',
  slide: '',
  badge: 'Lecture Figure',
  maxWidth: '820px',
  tall: false
});

const resolvedSrc = computed(() => withBase(props.src));
const resolvedSrc2 = computed(() => (props.src2 ? withBase(props.src2) : ''));
const isVector = computed(() => props.src.toLowerCase().endsWith('.svg'));

const cleanBadge = computed(() => {
  return props.badge.replace(/^[\u{1F300}-\u{1FAFF}\u{2600}-\u{27BF}\uFE0F\s]+/u, '').trim() || 'Figure';
});

const isMounted = ref(false);
const isOpen = ref(false);
const activeIndex = ref(0);
const zoomScale = ref(1);
const panX = ref(0);
const panY = ref(0);
const isDragging = ref(false);

let dragStartX = 0;
let dragStartY = 0;
let startPanX = 0;
let startPanY = 0;

const activeSrc = computed(() => (activeIndex.value === 1 && resolvedSrc2.value ? resolvedSrc2.value : resolvedSrc.value));
const activeAlt = computed(() => {
  if (activeIndex.value === 1 && props.src2) {
    return props.alt2 || props.caption || 'Companion diagram';
  }
  return props.alt || props.caption || 'Course diagram';
});

function openZoom(index: number) {
  activeIndex.value = index;
  resetView();
  isOpen.value = true;
  if (typeof document !== 'undefined') {
    document.body.style.overflow = 'hidden';
  }
}

function closeZoom() {
  isOpen.value = false;
  isDragging.value = false;
  if (typeof document !== 'undefined') {
    document.body.style.overflow = '';
  }
}

function switchImage(index: number) {
  activeIndex.value = index;
  resetView();
}

function resetView() {
  zoomScale.value = 1;
  panX.value = 0;
  panY.value = 0;
}

function setZoom(val: number) {
  zoomScale.value = Math.min(3.5, Math.max(0.75, Number(val.toFixed(2))));
  if (zoomScale.value <= 1) {
    panX.value = 0;
    panY.value = 0;
  }
}

function adjustZoom(delta: number) {
  setZoom(zoomScale.value + delta);
}

function toggleDoubleClickZoom() {
  if (zoomScale.value > 1.1) {
    resetView();
  } else {
    setZoom(1.85);
  }
}

function onWheel(e: WheelEvent) {
  const delta = e.deltaY < 0 ? 0.2 : -0.2;
  adjustZoom(delta);
}

function onPointerDown(e: PointerEvent) {
  if (zoomScale.value <= 1) return;
  isDragging.value = true;
  dragStartX = e.clientX;
  dragStartY = e.clientY;
  startPanX = panX.value;
  startPanY = panY.value;
  (e.currentTarget as HTMLElement)?.setPointerCapture?.(e.pointerId);
}

function onPointerMove(e: PointerEvent) {
  if (!isDragging.value) return;
  panX.value = startPanX + (e.clientX - dragStartX);
  panY.value = startPanY + (e.clientY - dragStartY);
}

function onPointerUp(e: PointerEvent) {
  if (!isDragging.value) return;
  isDragging.value = false;
  (e.currentTarget as HTMLElement)?.releasePointerCapture?.(e.pointerId);
}

function onKeyDown(e: KeyboardEvent) {
  if (!isOpen.value) return;
  if (e.key === 'Escape') {
    closeZoom();
  } else if (e.key === '+' || e.key === '=') {
    e.preventDefault();
    adjustZoom(0.25);
  } else if (e.key === '-') {
    e.preventDefault();
    adjustZoom(-0.25);
  } else if (e.key === '0') {
    e.preventDefault();
    resetView();
  } else if (e.key === 'ArrowRight' && props.src2) {
    switchImage(activeIndex.value === 0 ? 1 : 0);
  } else if (e.key === 'ArrowLeft' && props.src2) {
    switchImage(activeIndex.value === 0 ? 1 : 0);
  }
}

onMounted(() => {
  isMounted.value = true;
  window.addEventListener('keydown', onKeyDown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', onKeyDown);
  if (typeof document !== 'undefined') {
    document.body.style.overflow = '';
  }
});
</script>

<style scoped>
.lecture-fig-card {
  margin: 1.85rem 0;
  border-radius: 20px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg-soft);
  overflow: hidden;
  font-family: var(--vp-font-family-base);
  box-shadow: 0 1px 3px rgba(32, 33, 36, 0.04);
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.lecture-fig-card:hover {
  border-color: var(--vp-c-brand-1);
  box-shadow: 0 6px 20px rgba(26, 115, 232, 0.07);
}

.lecture-fig-stage {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 1.15rem;
  padding: 1.35rem 1.5rem;
  background: #ffffff;
  border-bottom: 1px solid var(--vp-c-gutter);
}

.dark .lecture-fig-stage {
  background: #fbfcfd;
  border-bottom-color: var(--vp-c-divider);
}

.lecture-fig-frame {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  cursor: zoom-in;
  border-radius: 10px;
  outline: none;
  transition: transform 0.2s cubic-bezier(0.34, 0.8, 0.34, 1);
}

.lecture-fig-frame:hover,
.lecture-fig-frame:focus-visible {
  transform: scale(1.008);
}

.lecture-fig-frame:focus-visible {
  box-shadow: 0 0 0 3px rgba(26, 115, 232, 0.35);
}

.lecture-fig-img {
  display: block;
  width: 100%;
  max-width: 100%;
  height: auto;
  max-height: 580px;
  object-fit: contain;
  border-radius: 8px;
}

.lecture-fig-card.is-tall .lecture-fig-img {
  max-height: none;
}

.zoom-hint {
  position: absolute;
  bottom: 10px;
  right: 10px;
  display: inline-flex;
  align-items: center;
  gap: 0.32rem;
  padding: 0.28rem 0.68rem;
  border-radius: 999px;
  background: rgba(15, 23, 42, 0.82);
  backdrop-filter: blur(6px);
  color: #f8fafc;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.01em;
  opacity: 0;
  transform: translateY(2px);
  transition: opacity 0.18s ease, transform 0.18s ease;
  pointer-events: none;
}

.lecture-fig-frame:hover .zoom-hint,
.lecture-fig-frame:focus-visible .zoom-hint {
  opacity: 1;
  transform: translateY(0);
}

.lecture-fig-caption {
  display: flex;
  flex-direction: column;
  gap: 0.42rem;
  padding: 0.88rem 1.25rem;
  font-size: 0.86rem;
  line-height: 1.56;
  color: var(--vp-c-text-2);
}

.lecture-fig-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.5rem;
}

.lecture-fig-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.16rem 0.65rem;
  border-radius: 999px;
  font-size: 0.72rem;
  font-weight: 500;
  letter-spacing: 0.02em;
  background: var(--vp-c-brand-soft);
  color: var(--vp-c-brand-2);
}

.lecture-fig-hd-pill {
  display: inline-flex;
  align-items: center;
  padding: 0.14rem 0.55rem;
  border-radius: 999px;
  font-size: 0.68rem;
  font-weight: 500;
  letter-spacing: 0.03em;
  background: rgba(15, 157, 88, 0.12);
  color: #137333;
}

.dark .lecture-fig-hd-pill {
  background: rgba(52, 168, 83, 0.18);
  color: #81c995;
}

.lecture-fig-slide {
  font-size: 0.75rem;
  font-weight: 500;
  font-family: var(--vp-font-family-mono);
  color: var(--vp-c-text-2);
}

.lecture-fig-text {
  color: var(--vp-c-text-1);
}

@media (max-width: 768px) {
  .lecture-fig-stage {
    padding: 0.9rem;
  }
  .lecture-fig-stage.dual-stage .lecture-fig-frame {
    max-width: 100% !important;
  }
}

/* Interactive Pro Lightbox */
.lecture-lightbox {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(11, 15, 25, 0.92);
  backdrop-filter: blur(8px);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.5rem 1.25rem;
  font-family: var(--vp-font-family-base);
}

.lightbox-toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.65rem;
  z-index: 10;
  padding: 0.42rem 0.65rem;
  border-radius: 999px;
  background: rgba(30, 41, 59, 0.88);
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
}

.lightbox-toolbar-group {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
}

.lightbox-toolbar-group + .lightbox-toolbar-group {
  padding-left: 0.55rem;
  border-left: 1px solid rgba(255, 255, 255, 0.14);
}

.lb-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.32rem;
  height: 32px;
  min-width: 32px;
  padding: 0 0.55rem;
  border-radius: 999px;
  border: 1px solid transparent;
  background: transparent;
  color: #e2e8f0;
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  text-decoration: none;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.lb-btn:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.14);
  color: #ffffff;
}

.lb-btn:disabled {
  opacity: 0.35;
  cursor: not-allowed;
}

.lb-btn.active {
  background: #1a73e8;
  color: #ffffff;
}

.lb-zoom-readout {
  min-width: 52px;
  height: 30px;
  padding: 0 0.45rem;
  border: none;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
  color: #f8fafc;
  font-family: var(--vp-font-family-mono);
  font-size: 0.78rem;
  font-weight: 500;
  cursor: pointer;
}

.lb-close-btn {
  background: rgba(234, 67, 53, 0.18);
  color: #fca5a5;
}

.lb-close-btn:hover {
  background: rgba(234, 67, 53, 0.85) !important;
  color: #ffffff !important;
}

.lightbox-stage {
  flex: 1;
  width: 100%;
  max-width: 96vw;
  min-height: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin: 0.75rem 0;
  cursor: zoom-in;
  user-select: none;
}

.lightbox-stage.is-zoomed {
  cursor: grab;
}

.lightbox-stage.is-dragging {
  cursor: grabbing;
}

.lightbox-img {
  max-width: 90vw;
  max-height: 76vh;
  object-fit: contain;
  background: #ffffff;
  padding: 1rem;
  border-radius: 14px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55);
  transition: transform 0.12s ease-out;
  transform-origin: center center;
}

.lightbox-stage.is-dragging .lightbox-img {
  transition: none;
}

.lightbox-footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.28rem;
  max-width: 820px;
  text-align: center;
}

.lightbox-caption {
  margin: 0;
  color: #f1f5f9;
  font-size: 0.88rem;
  line-height: 1.5;
}

.lightbox-slide-tag {
  margin-left: 0.45rem;
  padding: 0.12rem 0.5rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.12);
  color: #cbd5e1;
  font-family: var(--vp-font-family-mono);
  font-size: 0.75rem;
}

.lightbox-hint {
  font-size: 0.72rem;
  color: #94a3b8;
}
</style>
