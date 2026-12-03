<template>
  <div class="reading-progress-wrap" aria-hidden="true">
    <div class="reading-progress-bar" :style="{ width: `${progress}%` }"></div>
  </div>

  <transition name="btt-fade">
    <button
      v-if="showBackToTop"
      type="button"
      class="back-to-top-btn"
      aria-label="Scroll back to top"
      title="Back to top"
      @click="scrollToTop"
    >
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="18 15 12 9 6 15" />
      </svg>
      <span>Top</span>
    </button>
  </transition>
</template>

<script setup lang="ts">
import { ref, watch, nextTick, onMounted, onUnmounted } from 'vue';
import { useRoute } from 'vitepress';

const route = useRoute();
const progress = ref(0);
const showBackToTop = ref(false);

function updateScroll() {
  if (typeof window === 'undefined') return;
  const scrollTop = window.scrollY || document.documentElement.scrollTop || 0;
  const docHeight = document.documentElement.scrollHeight - document.documentElement.clientHeight;
  progress.value = docHeight > 0 ? Math.min(100, Math.max(0, (scrollTop / docHeight) * 100)) : 0;
  showBackToTop.value = scrollTop > 520;
}

function scrollToTop() {
  if (typeof window === 'undefined') return;
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

watch(
  () => route.path,
  async () => {
    await nextTick();
    updateScroll();
  }
);

onMounted(() => {
  updateScroll();
  window.addEventListener('scroll', updateScroll, { passive: true });
  window.addEventListener('resize', updateScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener('scroll', updateScroll);
  window.removeEventListener('resize', updateScroll);
});
</script>

<style scoped>
.reading-progress-wrap {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  z-index: 60;
  pointer-events: none;
  background: transparent;
}

.reading-progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #1a73e8 0%, #4285f4 35%, #a142f4 68%, #34a853 100%);
  transition: width 0.08s linear;
}

.back-to-top-btn {
  position: fixed;
  right: 1.5rem;
  bottom: 1.5rem;
  z-index: 50;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.5rem 0.9rem;
  border-radius: 999px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg-elv);
  color: var(--vp-c-text-1);
  font-family: var(--vp-font-family-base);
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(32, 33, 36, 0.12);
  transition: transform 0.18s ease, border-color 0.18s ease, color 0.18s ease, background-color 0.18s ease;
}

.back-to-top-btn:hover {
  border-color: var(--vp-c-brand-1);
  color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
  transform: translateY(-2px);
}

.btt-fade-enter-active,
.btt-fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.btt-fade-enter-from,
.btt-fade-leave-to {
  opacity: 0;
  transform: translateY(8px);
}

@media (max-width: 640px) {
  .back-to-top-btn {
    right: 1rem;
    bottom: 1rem;
    padding: 0.45rem 0.75rem;
  }
}
</style>
