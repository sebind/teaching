<template>
  <div class="quiz-container">
    <div class="quiz-header">
      <div class="quiz-title-area">
        <div class="quiz-badge">Interactive Assessment</div>
        <h3 class="quiz-title">{{ title || 'Concept Check & Knowledge Quiz' }}</h3>
      </div>
      <div class="quiz-header-right">
        <div class="quiz-score-badge" v-if="answeredCount > 0">
          Score: <span class="score-num">{{ score }}</span> / {{ questions.length }}
          <span class="score-pct">({{ scorePct }}%)</span>
        </div>
        <button
          v-if="answeredCount > 0 && missedCount > 0"
          type="button"
          class="filter-btn"
          :class="{ active: showMissedOnly }"
          @click="showMissedOnly = !showMissedOnly"
        >
          {{ showMissedOnly ? 'Show All' : `Review Missed (${missedCount})` }}
        </button>
      </div>
    </div>

    <!-- Progress Bar -->
    <div class="quiz-progress-track">
      <div
        class="quiz-progress-fill"
        :style="{ width: `${questions.length ? (answeredCount / questions.length) * 100 : 0}%` }"
      ></div>
    </div>

    <!-- Completion Mastery Banner -->
    <transition name="fade">
      <div v-if="isComplete" class="mastery-banner" :class="masteryTier.cls">
        <div class="mastery-info">
          <span class="mastery-tier-pill">{{ masteryTier.label }}</span>
          <p class="mastery-msg">
            You answered <strong>{{ score }} of {{ questions.length }}</strong> questions correctly ({{ scorePct }}%). {{ masteryTier.note }}
          </p>
        </div>
        <div class="mastery-actions">
          <button
            v-if="missedCount > 0"
            type="button"
            class="retake-btn"
            @click="retryMissed"
          >
            Retry Missed ({{ missedCount }})
          </button>
          <button type="button" class="retake-btn primary" @click="resetQuiz">
            ↺ Retake Full Quiz
          </button>
        </div>
      </div>
    </transition>

    <!-- Questions List -->
    <div class="quiz-questions">
      <div
        v-for="item in visibleQuestions"
        :key="item.idx"
        class="question-card"
        :class="{
          'is-answered': selectedAnswers[item.idx] !== undefined,
          'is-correct': selectedAnswers[item.idx] === item.q.answer,
          'is-incorrect': selectedAnswers[item.idx] !== undefined && selectedAnswers[item.idx] !== item.q.answer
        }"
      >
        <div class="question-meta">
          <span class="question-number">Question {{ item.idx + 1 }} of {{ questions.length }}</span>
          <span
            v-if="selectedAnswers[item.idx] !== undefined"
            class="result-pill"
            :class="selectedAnswers[item.idx] === item.q.answer ? 'pill-correct' : 'pill-incorrect'"
          >
            {{ selectedAnswers[item.idx] === item.q.answer ? '✓ Correct' : '✗ Review Solution' }}
          </span>
        </div>

        <p class="question-text">{{ item.q.question }}</p>

        <div class="options-grid">
          <button
            v-for="(opt, optIdx) in item.q.options"
            :key="optIdx"
            type="button"
            class="option-btn"
            :class="{
              'opt-selected': selectedAnswers[item.idx] === optIdx,
              'opt-correct': selectedAnswers[item.idx] !== undefined && optIdx === item.q.answer,
              'opt-wrong': selectedAnswers[item.idx] === optIdx && optIdx !== item.q.answer,
              'opt-dimmed': selectedAnswers[item.idx] !== undefined && optIdx !== item.q.answer && selectedAnswers[item.idx] !== optIdx
            }"
            :disabled="selectedAnswers[item.idx] !== undefined"
            @click="selectOption(item.idx, optIdx)"
          >
            <span class="opt-indicator">
              <span v-if="selectedAnswers[item.idx] === undefined">
                {{ ['A', 'B', 'C', 'D', 'E'][optIdx] || optIdx + 1 }}
              </span>
              <span v-else-if="optIdx === item.q.answer">✓</span>
              <span v-else-if="selectedAnswers[item.idx] === optIdx">✗</span>
              <span v-else>{{ ['A', 'B', 'C', 'D', 'E'][optIdx] || optIdx + 1 }}</span>
            </span>
            <span class="opt-label">{{ opt }}</span>
          </button>
        </div>

        <!-- Explanation Drawer -->
        <transition name="fade">
          <div
            v-if="selectedAnswers[item.idx] !== undefined"
            class="explanation-box"
            :class="selectedAnswers[item.idx] === item.q.answer ? 'exp-correct' : 'exp-incorrect'"
          >
            <div class="exp-title">
              <span class="exp-dot" :class="selectedAnswers[item.idx] === item.q.answer ? 'dot-ok' : 'dot-err'"></span>
              <strong>Solution &amp; Explanation</strong>
            </div>
            <p class="exp-content">{{ item.q.explanation }}</p>
          </div>
        </transition>
      </div>
    </div>

    <!-- Quiz Footer / Retake Action -->
    <div class="quiz-footer" v-if="answeredCount > 0">
      <div class="footer-summary">
        <span>Completed {{ answeredCount }} of {{ questions.length }} questions</span>
      </div>
      <div class="footer-actions">
        <button v-if="missedCount > 0" type="button" class="retake-btn" @click="retryMissed">
          Retry Missed ({{ missedCount }})
        </button>
        <button type="button" class="retake-btn" @click="resetQuiz">
          ↺ Reset &amp; Retake Quiz
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

interface QuizQuestion {
  question: string;
  options: string[];
  answer: number;
  explanation: string;
}

const props = withDefaults(
  defineProps<{
    title?: string;
    questions?: QuizQuestion[];
  }>(),
  {
    title: 'Concept Check & Knowledge Quiz',
    questions: () => []
  }
);

const selectedAnswers = ref<Record<number, number>>({});
const showMissedOnly = ref(false);

const answeredCount = computed(() => Object.keys(selectedAnswers.value).length);

const score = computed(() => {
  let s = 0;
  for (let i = 0; i < props.questions.length; i++) {
    if (selectedAnswers.value[i] === props.questions[i].answer) {
      s++;
    }
  }
  return s;
});

const scorePct = computed(() =>
  props.questions.length ? Math.round((score.value / props.questions.length) * 100) : 0
);

const missedCount = computed(() => {
  let m = 0;
  for (const key of Object.keys(selectedAnswers.value)) {
    const i = Number(key);
    if (selectedAnswers.value[i] !== props.questions[i]?.answer) m++;
  }
  return m;
});

const isComplete = computed(
  () => props.questions.length > 0 && answeredCount.value === props.questions.length
);

const masteryTier = computed(() => {
  if (scorePct.value >= 85) {
    return {
      cls: 'tier-high',
      label: 'Mastery Achieved',
      note: 'Excellent command of the physical principles and derivations.'
    };
  }
  if (scorePct.value >= 60) {
    return {
      cls: 'tier-mid',
      label: 'Solid Foundation',
      note: 'Review the missed explanations below to lock in full exam readiness.'
    };
  }
  return {
    cls: 'tier-low',
    label: 'Needs Review',
    note: 'Revisit the worked examples and retry the missed questions.'
  };
});

const visibleQuestions = computed(() => {
  return props.questions
    .map((q, idx) => ({ q, idx }))
    .filter((item) => {
      if (!showMissedOnly.value) return true;
      return (
        selectedAnswers.value[item.idx] !== undefined &&
        selectedAnswers.value[item.idx] !== item.q.answer
      );
    });
});

function selectOption(qIdx: number, optIdx: number) {
  if (selectedAnswers.value[qIdx] !== undefined) return;
  selectedAnswers.value = {
    ...selectedAnswers.value,
    [qIdx]: optIdx
  };
}

function retryMissed() {
  const next: Record<number, number> = {};
  for (let i = 0; i < props.questions.length; i++) {
    if (selectedAnswers.value[i] === props.questions[i].answer) {
      next[i] = selectedAnswers.value[i];
    }
  }
  selectedAnswers.value = next;
  showMissedOnly.value = false;
}

function resetQuiz() {
  selectedAnswers.value = {};
  showMissedOnly.value = false;
}
</script>

<style scoped>
.quiz-container {
  margin: 2.2rem 0;
  background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider);
  border-radius: 24px;
  padding: 1.75rem;
  font-family: var(--vp-font-family-base);
}

.quiz-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.quiz-header-right {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.quiz-badge {
  display: inline-block;
  font-size: 0.74rem;
  font-weight: 500;
  letter-spacing: 0.03em;
  color: var(--vp-c-brand-2);
  background: var(--vp-c-brand-soft);
  padding: 0.22rem 0.7rem;
  border-radius: 999px;
  margin-bottom: 0.35rem;
}

.quiz-title {
  margin: 0;
  font-size: 1.35rem;
  font-weight: 400;
  letter-spacing: -0.015em;
  color: var(--vp-c-text-1);
  line-height: 1.3;
}

.quiz-score-badge {
  font-size: 0.9rem;
  font-weight: 500;
  padding: 0.38rem 0.9rem;
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-divider);
  border-radius: 999px;
  color: var(--vp-c-text-1);
}

.score-num {
  color: var(--vp-c-brand-1);
  font-weight: 600;
}

.score-pct {
  color: var(--vp-c-text-2);
  font-size: 0.82rem;
  margin-left: 0.2rem;
}

.filter-btn {
  padding: 0.38rem 0.82rem;
  border-radius: 999px;
  border: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg);
  color: var(--vp-c-text-2);
  font-size: 0.8rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.18s ease;
}

.filter-btn:hover,
.filter-btn.active {
  border-color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
  color: var(--vp-c-brand-2);
}

.quiz-progress-track {
  width: 100%;
  height: 6px;
  background: var(--vp-c-gutter);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 1.45rem;
}

.quiz-progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #1a73e8, #4285f4, #34a853);
  transition: width 0.35s ease;
}

.mastery-banner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1.1rem 1.35rem;
  border-radius: 18px;
  margin-bottom: 1.4rem;
  border: 1px solid var(--vp-c-divider);
}

.mastery-banner.tier-high {
  background: #e6f4ea;
  border-color: #81c995;
}

.dark .mastery-banner.tier-high {
  background: rgba(52, 168, 83, 0.14);
  border-color: rgba(129, 201, 149, 0.35);
}

.mastery-banner.tier-mid {
  background: #e8f0fe;
  border-color: #aecbfa;
}

.dark .mastery-banner.tier-mid {
  background: rgba(138, 180, 248, 0.14);
  border-color: rgba(138, 180, 248, 0.35);
}

.mastery-banner.tier-low {
  background: #fef7e0;
  border-color: #fde293;
}

.dark .mastery-banner.tier-low {
  background: rgba(251, 188, 4, 0.14);
  border-color: rgba(253, 214, 99, 0.35);
}

.mastery-tier-pill {
  display: inline-block;
  font-size: 0.74rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: var(--vp-c-text-1);
  margin-bottom: 0.25rem;
}

.mastery-msg {
  margin: 0;
  font-size: 0.92rem;
  color: var(--vp-c-text-1);
}

.mastery-actions,
.footer-actions {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.quiz-questions {
  display: flex;
  flex-direction: column;
  gap: 1.35rem;
}

.question-card {
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-gutter);
  border-radius: 20px;
  padding: 1.4rem;
  transition: border-color 0.25s, box-shadow 0.25s;
}

.question-card.is-correct {
  border-color: #81c995;
}

.question-card.is-incorrect {
  border-color: #f28b82;
}

.question-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.question-number {
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--vp-c-text-2);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.result-pill {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.2rem 0.65rem;
  border-radius: 999px;
}

.pill-correct {
  background: rgba(34, 197, 94, 0.15);
  color: #137333;
}

.dark .pill-correct {
  color: #81c995;
}

.pill-incorrect {
  background: rgba(239, 68, 68, 0.15);
  color: #c5221f;
}

.dark .pill-incorrect {
  color: #f28b82;
}

.question-text {
  font-size: 1.02rem;
  font-weight: 500;
  color: var(--vp-c-text-1);
  margin: 0 0 1rem 0;
  line-height: 1.56;
}

.options-grid {
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
}

.option-btn {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  width: 100%;
  text-align: left;
  padding: 0.78rem 1.05rem;
  background: var(--vp-c-bg-soft);
  border: 1px solid var(--vp-c-divider);
  border-radius: 14px;
  cursor: pointer;
  font-size: 0.94rem;
  color: var(--vp-c-text-1);
  transition: all 0.2s cubic-bezier(0.34, 0.8, 0.34, 1);
}

.option-btn:hover:not(:disabled) {
  border-color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
  transform: translateX(2px);
}

.option-btn:disabled {
  cursor: default;
}

.opt-indicator {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  font-size: 0.8rem;
  font-weight: 500;
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-divider);
  flex-shrink: 0;
  color: var(--vp-c-text-2);
}

.opt-correct {
  background: #e6f4ea !important;
  border-color: #34a853 !important;
  color: #202124 !important;
}

.dark .opt-correct {
  background: rgba(52, 168, 83, 0.16) !important;
  color: #e8eaed !important;
}

.opt-correct .opt-indicator {
  background: #1e8e3e;
  border-color: #1e8e3e;
  color: #ffffff;
}

.opt-wrong {
  background: #fce8e6 !important;
  border-color: #ea4335 !important;
  color: #202124 !important;
}

.dark .opt-wrong {
  background: rgba(234, 67, 53, 0.16) !important;
  color: #e8eaed !important;
}

.opt-wrong .opt-indicator {
  background: #d93025;
  border-color: #d93025;
  color: #ffffff;
}

.opt-dimmed {
  opacity: 0.58;
}

.explanation-box {
  margin-top: 1rem;
  padding: 0.95rem 1.15rem;
  border-radius: 14px;
  font-size: 0.92rem;
  line-height: 1.58;
}

.exp-correct {
  background: #e6f4ea;
  border: 1px solid #a8dab5;
  color: var(--vp-c-text-1);
}

.dark .exp-correct {
  background: rgba(52, 168, 83, 0.12);
  border-color: rgba(129, 201, 149, 0.35);
}

.exp-incorrect {
  background: #fce8e6;
  border: 1px solid #f6aea9;
  color: var(--vp-c-text-1);
}

.dark .exp-incorrect {
  background: rgba(234, 67, 53, 0.12);
  border-color: rgba(242, 139, 130, 0.35);
}

.exp-title {
  display: flex;
  align-items: center;
  gap: 0.48rem;
  margin-bottom: 0.35rem;
  color: var(--vp-c-text-1);
}

.exp-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex-shrink: 0;
}

.dot-ok {
  background: #1e8e3e;
}

.dot-err {
  background: #d93025;
}

.exp-content {
  margin: 0;
  color: var(--vp-c-text-2);
}

.quiz-footer {
  margin-top: 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  padding-top: 1rem;
  border-top: 1px solid var(--vp-c-divider);
}

.footer-summary {
  font-size: 0.88rem;
  color: var(--vp-c-text-2);
}

.retake-btn {
  padding: 0.5rem 1.15rem;
  font-size: 0.84rem;
  font-weight: 500;
  border-radius: 999px;
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-divider);
  color: var(--vp-c-text-1);
  cursor: pointer;
  transition: all 0.2s ease;
}

.retake-btn:hover {
  border-color: var(--vp-c-brand-1);
  color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-soft);
}

.retake-btn.primary {
  background: #1a73e8;
  border-color: #1a73e8;
  color: #ffffff;
}

.retake-btn.primary:hover {
  background: #185abc;
  border-color: #185abc;
  color: #ffffff;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}
</style>
