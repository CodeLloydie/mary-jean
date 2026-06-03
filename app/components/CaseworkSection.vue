<template>
  <section id="casework" ref="sectionRef" class="py-32 px-8 border-t border-edge bg-surface">
    <div class="max-w-6xl mx-auto">

      <!-- ── Header ─────────────────────────────────────────────────── -->
      <div
        :class="[
          'transition-all duration-700',
          visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'
        ]"
      >
        <div class="flex items-center gap-3 mb-5">
          <span class="text-gold text-[10px] opacity-60 select-none" aria-hidden="true">✦</span>
          <p class="font-mono text-ink-ghost text-sm tracking-[0.3em] uppercase">03 — Casework</p>
          <span class="text-gold text-[10px] opacity-60 select-none" aria-hidden="true">✦</span>
        </div>
        <div class="flex items-end justify-between mb-24">
          <h2 class="text-ink text-4xl sm:text-5xl font-light tracking-tight font-serif">Selected Casework</h2>
          <span class="text-ink-ghost text-sm tracking-widest uppercase hidden sm:block font-mono opacity-50">More cases coming</span>
        </div>
      </div>

      <!-- ── Timeline ───────────────────────────────────────────────── -->
      <div class="timeline-track relative">

        <!-- Animated gold spine -->
        <div class="spine-line" :class="{ drawn: visible }"></div>

        <!-- Case nodes -->
        <div
          v-for="(item, pi) in cases"
          :key="item.title"
          class="timeline-node relative"
          :class="pi % 2 === 0 ? 'node-right' : 'node-left'"
        >
          <!-- Gold ornamental dot -->
          <div
            class="spine-dot"
            :class="{ bloomed: visible }"
            :style="{ transitionDelay: visible ? `${pi * 150}ms` : '0ms' }"
          >
            <div class="dot-ring" :class="{ pulsing: visible }"></div>
            <div class="dot-core"></div>
          </div>

          <!-- Card wrapper handles stagger reveal -->
          <div
            class="card-wrapper"
            :class="[{ revealed: visible }, pi % 2 !== 0 ? 'from-left' : '']"
            :style="{ transitionDelay: visible ? `${pi * 150 + 80}ms` : '0ms' }"
          >
            <div class="case-card">

              <!-- Ghost numeral — editorial depth -->
              <span class="ghost-num font-display" aria-hidden="true">
                {{ String(pi + 1).padStart(2, '0') }}
              </span>

              <!-- Thumbnail zone -->
              <div class="thumb-wrap">
                <div class="thumb-placeholder">
                  <svg class="w-9 h-9" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z" />
                  </svg>
                  <span class="font-mono text-xs tracking-widest uppercase mt-1.5">Case File</span>
                </div>
                <!-- [Replace with: <img :src="item.image" :alt="item.title" class="absolute inset-0 w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" />] -->
                <div class="thumb-shimmer"></div>
                <span v-if="item.status" class="status-badge font-mono">
                  <span class="badge-dot"></span>{{ item.status }}
                </span>
              </div>

              <!-- Card body -->
              <div class="card-body">
                <h3 class="font-serif text-ink text-base font-medium tracking-wide leading-snug mb-3">
                  {{ item.title }}
                </h3>
                <div class="gold-rule mb-4"></div>
                <p class="font-serif italic text-ink-ghost text-sm leading-relaxed mb-5">
                  {{ item.description }}
                </p>
                <div class="flex flex-wrap gap-2 mb-5">
                  <span
                    v-for="tag in item.tags"
                    :key="tag"
                    class="tag-pill font-mono"
                  >{{ tag }}</span>
                </div>
                <div class="flex gap-5 items-center">
                  <a
                    v-if="item.reportUrl"
                    :href="item.reportUrl"
                    target="_blank"
                    rel="noopener"
                    class="link-btn font-mono text-xs tracking-widest uppercase"
                  >View Report ↗</a>
                  <a
                    v-if="item.researchUrl"
                    :href="item.researchUrl"
                    target="_blank"
                    rel="noopener"
                    class="link-btn font-mono text-xs tracking-widest uppercase"
                  >Research ↗</a>
                  <span
                    v-if="!item.reportUrl && !item.researchUrl"
                    class="font-mono text-xs tracking-widest uppercase text-ink-ghost opacity-30"
                  >Embargoed</span>
                </div>
              </div>

            </div>
          </div>
        </div>
      </div>

      <!-- Footer ornament -->
      <div
        :class="['mt-20 flex items-center gap-5 transition-all duration-700', visible ? 'opacity-100' : 'opacity-0']"
        style="transition-delay: 750ms"
      >
        <div class="flex-1 h-px bg-linear-to-r from-transparent via-edge to-transparent"></div>
        <span class="text-gold text-xs opacity-40 select-none" aria-hidden="true">✦</span>
        <div class="flex-1 h-px bg-linear-to-r from-transparent via-edge to-transparent"></div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
const sectionRef = ref<HTMLElement | null>(null)
const visible = ref(false)

const cases = [
  {
    title:       '[Case Study Title One]',
    description: '[Placeholder — Brief description of the case study, methodology used, findings, and outcome. Replace with actual casework details from client.]',
    tags:        ['[Case Type]', '[Methodology]', '[Jurisdiction]'],
    reportUrl:   null,
    researchUrl: null,
    status:      'Ongoing',
  },
  {
    title:       '[Case Study Title Two]',
    description: '[Placeholder — Brief description of the case study, forensic techniques applied, evidence gathered, and conclusions drawn.]',
    tags:        ['[Case Type]', '[Forensic Method]', '[Outcome]'],
    reportUrl:   null,
    researchUrl: null,
    status:      null,
  },
  {
    title:       '[Research / Thesis Title]',
    description: '[Placeholder — Research paper or thesis description. Include scope, research questions, and key findings. Replace with actual academic work.]',
    tags:        ['[Research Area]', '[Sample Size]', '[Year]'],
    reportUrl:   null,
    researchUrl: null,
    status:      null,
  },
  {
    title:       '[Community / Advocacy Work]',
    description: '[Placeholder — Description of community engagement, victim advocacy, or public safety consultation. Add client-supplied details here.]',
    tags:        ['[Program Type]', '[Beneficiaries]', '[Duration]'],
    reportUrl:   null,
    researchUrl: null,
    status:      null,
  },
]

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => { if (entry?.isIntersecting) visible.value = true },
    { threshold: 0.1 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})
</script>

<style scoped>
/* ── Gold spine ──────────────────────────────────────────────── */
.spine-line {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 0;                         /* mobile: flush left of track */
  width: 1px;
  background: linear-gradient(
    to bottom,
    transparent 0%,
    var(--accent-gold) 6%,
    var(--accent-gold) 94%,
    transparent 100%
  );
  opacity: 0.4;
  transform-origin: top center;
  transform: scaleY(0);
  transition: transform 1.6s cubic-bezier(0.76, 0, 0.24, 1);
}
.spine-line.drawn { transform: scaleY(1); }

@media (min-width: 768px) {
  .spine-line {
    left: 50%;
    margin-left: -0.5px;
  }
}

/* ── Node positioning ────────────────────────────────────────── */
.timeline-node {
  padding-left: 2.75rem;          /* mobile: card sits right of spine */
  margin-bottom: 4rem;
}
.timeline-node:last-child { margin-bottom: 0; }

@media (min-width: 768px) {
  .timeline-node { padding-left: 0; }
  .node-right { padding-right: calc(50% + 2rem); }   /* card on left half  */
  .node-left  { padding-left:  calc(50% + 2rem); }   /* card on right half */
}

/* ── Ornamental dot ──────────────────────────────────────────── */
.spine-dot {
  position: absolute;
  left: 0;
  top: 2rem;
  width: 1.5rem;
  height: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transform: translateX(-50%) scale(0);
  transition: transform 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
  z-index: 1;
}
.spine-dot.bloomed { transform: translateX(-50%) scale(1); }

@media (min-width: 768px) {
  .spine-dot { left: 50%; }
}

.dot-core {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: var(--accent-gold);
  position: relative;
  z-index: 1;
  box-shadow: 0 0 8px rgba(194, 145, 58, 0.7);
}

.dot-ring {
  position: absolute;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 1px solid var(--accent-gold);
  opacity: 0.35;
}
.dot-ring.pulsing {
  animation: ring-pulse 2.6s ease-in-out infinite;
}
@keyframes ring-pulse {
  0%, 100% { transform: scale(1);   opacity: 0.35; }
  55%       { transform: scale(2.4); opacity: 0;    }
}

/* ── Card wrapper — owns the reveal animation ────────────────── */
.card-wrapper {
  opacity: 0;
  transform: translateX(28px);
  transition: opacity 0.65s ease, transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
}
.card-wrapper.from-left { transform: translateX(-28px); }
.card-wrapper.revealed  { opacity: 1; transform: translateX(0); }

/* ── Case card ───────────────────────────────────────────────── */
.case-card {
  position: relative;
  border-radius: 1rem;
  border: 1px solid var(--border-line);
  background-color: var(--bg-elevated);
  overflow: hidden;
  box-shadow:
    0 0 40px rgba(194, 145, 58, 0.06),
    0 4px 24px rgba(0, 0, 0, 0.28);
  transition:
    box-shadow 0.35s ease,
    border-color 0.35s ease,
    transform 0.35s ease;
}
.case-card:hover {
  transform: translateY(-3px);
  border-color: rgba(194, 145, 58, 0.3);
  box-shadow:
    0 0 64px rgba(194, 145, 58, 0.14),
    0 10px 40px rgba(0, 0, 0, 0.38);
}

/* Gold filigree corners — appear on hover */
.case-card::before,
.case-card::after {
  content: '';
  position: absolute;
  width: 14px;
  height: 14px;
  border-color: var(--accent-gold);
  border-style: solid;
  opacity: 0;
  transition: opacity 0.35s ease;
  z-index: 3;
  pointer-events: none;
}
.case-card::before {
  top: 10px;
  left: 10px;
  border-width: 1px 0 0 1px;
}
.case-card::after {
  bottom: 10px;
  right: 10px;
  border-width: 0 1px 1px 0;
}
.case-card:hover::before,
.case-card:hover::after { opacity: 0.55; }

/* ── Ghost numeral ───────────────────────────────────────────── */
.ghost-num {
  position: absolute;
  top: -0.5rem;
  right: 0.75rem;
  font-size: 5.5rem;
  line-height: 1;
  color: var(--accent-gold);
  opacity: 0.045;
  user-select: none;
  pointer-events: none;
  z-index: 0;
}

/* ── Thumbnail ───────────────────────────────────────────────── */
.thumb-wrap {
  position: relative;
  aspect-ratio: 16 / 9;
  background-color: var(--bg-base);
  border-bottom: 1px solid var(--border-line);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.thumb-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
  color: var(--text-muted);
  opacity: 0.3;
}

/* Warm shimmer on hover */
.thumb-shimmer {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    135deg,
    transparent 0%,
    rgba(194, 145, 58, 0.06) 50%,
    transparent 100%
  );
  opacity: 0;
  transition: opacity 0.4s ease;
}
.case-card:hover .thumb-shimmer { opacity: 1; }

/* Status badge — rounded pill */
.status-badge {
  position: absolute;
  top: 0.75rem;
  left: 0.75rem;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.2rem 0.65rem;
  background: rgba(47, 83, 216, 0.14);
  border: 1px solid rgba(47, 83, 216, 0.32);
  border-radius: 9999px;
  color: var(--accent);
  font-size: 0.625rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}
.badge-dot {
  display: inline-block;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background-color: var(--accent);
  flex-shrink: 0;
  animation: badge-blink 2s ease-in-out infinite;
}
@keyframes badge-blink {
  0%, 100% { opacity: 1;    }
  50%       { opacity: 0.2; }
}

/* ── Card body ───────────────────────────────────────────────── */
.card-body {
  padding: 1.5rem;
  position: relative;
  z-index: 1;
}

/* Thin gold gradient rule */
.gold-rule {
  height: 1px;
  background: linear-gradient(to right, var(--accent-gold), transparent);
  opacity: 0.22;
}

/* Tag pills — rounded gold-tinted */
.tag-pill {
  padding: 0.2rem 0.7rem;
  background-color: rgba(194, 145, 58, 0.08);
  border: 1px solid rgba(194, 145, 58, 0.18);
  border-radius: 9999px;
  color: var(--accent-gold);
  opacity: 0.85;
  font-size: 0.68rem;
  letter-spacing: 0.04em;
}

/* Link buttons */
.link-btn {
  color: var(--text-secondary);
  transition: color 0.2s ease;
  letter-spacing: 0.08em;
}
.link-btn:hover { color: var(--accent-gold); }

/* ── Reduced motion ──────────────────────────────────────────── */
@media (prefers-reduced-motion: reduce) {
  .spine-line   { transition: none; }
  .spine-dot    { transition: opacity 0.3s ease; transform: translateX(-50%) scale(1) !important; }
  .card-wrapper { transition: opacity 0.3s ease; transform: none !important; }
  .case-card    { transition: none; }
  .dot-ring.pulsing { animation: none; }
  .badge-dot    { animation: none; }
}
</style>
