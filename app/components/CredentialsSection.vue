<template>
  <section id="credentials" ref="sectionRef" class="py-32 px-8 border-t border-edge bg-page overflow-hidden">
    <div class="max-w-6xl mx-auto">

      <!-- Header -->
      <div
        :class="['transition-all duration-700 mb-16', visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8']">
        <p class="text-ink-ghost text-sm tracking-[0.3em] uppercase mb-5">04 — Credentials</p>
        <div class="flex items-end justify-between mb-3">
          <h2 class="text-ink text-4xl sm:text-5xl font-light tracking-tight font-serif">Education & Experience</h2>
        </div>
        <!-- Ornamental divider -->
        <div class="flex items-center gap-4 mb-6">
          <div class="h-px flex-1 bg-linear-to-r from-transparent via-edge to-transparent" />
          <span class="text-gold text-xs tracking-[0.4em] uppercase font-mono opacity-70">✦ ✦ ✦</span>
          <div class="h-px flex-1 bg-linear-to-r from-transparent via-edge to-transparent" />
        </div>
        <p class="text-ink-ghost text-sm font-serif italic mb-8 opacity-70">A record of dedication, scholarship & service</p>
        <!-- Legend -->
        <div class="flex items-center gap-8 flex-wrap">
          <div class="flex items-center gap-2.5">
            <span class="legend-gem legend-edu" />
            <span class="text-ink-ghost text-xs tracking-widest uppercase">Education</span>
          </div>
          <div class="flex items-center gap-2.5">
            <span class="legend-gem legend-exp" />
            <span class="text-ink-ghost text-xs tracking-widest uppercase">Field Work</span>
          </div>
          <span class="text-ink-ghost text-xs font-serif italic hidden sm:block ml-auto opacity-50">
            Click any file to open
          </span>
        </div>
      </div>

      <!-- Evidence Board -->
      <div ref="boardRef" class="board-container relative">

        <!-- Thread SVG overlay (desktop only) -->
        <svg
          class="absolute inset-0 w-full h-full pointer-events-none hidden md:block"
          style="z-index: 0; overflow: visible;"
          aria-hidden="true"
        >
          <defs>
            <filter id="glow-gold">
              <feGaussianBlur stdDeviation="2" result="blur" />
              <feMerge><feMergeNode in="blur" /><feMergeNode in="SourceGraphic" /></feMerge>
            </filter>
          </defs>
          <g v-if="threads.length">
            <path
              v-for="(t, i) in threads"
              :key="'thread-' + i"
              :d="t.d"
              fill="none"
              stroke="var(--accent-gold)"
              stroke-width="1.5"
              stroke-opacity="0.45"
              stroke-linecap="round"
              filter="url(#glow-gold)"
              :stroke-dasharray="t.length"
              class="thread-path"
              :style="{
                strokeDashoffset: threadDrawn ? '0' : String(t.length),
                transition: `stroke-dashoffset 0.9s ease ${600 + i * 150}ms`,
              }"
            />
            <circle
              v-for="(pt, pi) in threadPoints"
              :key="'knot-' + pi"
              :cx="pt.x"
              :cy="pt.y"
              r="3.5"
              fill="var(--accent-gold)"
              class="thread-knot"
              :style="{
                opacity: threadDrawn ? '0.7' : '0',
                transition: `opacity 0.4s ease ${800 + pi * 100}ms`,
              }"
            />
          </g>
        </svg>

        <!-- Bento grid -->
        <div class="relative grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8 md:gap-y-10" style="z-index: 1;">
          <div
            v-for="(file, i) in files"
            :key="i"
            :ref="(el) => { if (el) cardRefs[i] = el as HTMLElement }"
            class="card-wrap"
            :class="[
              file.colSpan === 2 ? 'md:col-span-2' : 'md:col-span-1',
              visible ? 'card-in' : 'card-out',
            ]"
            :style="{
              '--rot': `${file.rot}deg`,
              transitionDelay: visible ? `${i * 90}ms` : '0ms',
            }"
          >
            <!-- Jewel pin -->
            <div class="gem-wrap">
              <div class="gem" :class="file.kind === 'education' ? 'gem-edu' : 'gem-exp'" />
              <div class="gem-shine" />
            </div>

            <!-- Flip scene -->
            <div
              class="card-scene"
              :class="{ 'is-flipped': flipped[i] }"
              :style="{ minHeight: file.colSpan === 2 ? '210px' : '280px' }"
              role="button"
              tabindex="0"
              :aria-pressed="flipped[i] || false"
              :aria-label="flipped[i] ? `Close ${file.title} file` : `Open ${file.title} file`"
              @click="flip(i)"
              @keydown.enter.prevent="flip(i)"
              @keydown.space.prevent="flip(i)"
            >

              <!-- ── FRONT ── -->
              <div class="card-face face-front">
                <!-- Corner fold -->
                <div class="corner-fold" />
                <!-- Top shimmer -->
                <div class="card-shimmer" />

                <div class="p-7 pt-11 flex flex-col h-full">
                  <!-- Kind stamp -->
                  <span
                    class="kind-stamp mb-4"
                    :class="file.kind === 'education' ? 'stamp-edu' : 'stamp-exp'"
                  >
                    {{ file.kind === 'education' ? '✦ Education' : '◉ Field Work' }}
                  </span>

                  <p class="text-ink-ghost text-[11px] tracking-[0.22em] uppercase font-mono mb-2 leading-none">
                    {{ file.year }}
                  </p>
                  <h3 class="text-ink text-base sm:text-lg font-medium tracking-wide font-serif leading-snug mb-1.5">
                    {{ file.title }}
                  </h3>
                  <p class="text-ink-dim text-sm leading-snug font-serif italic">{{ file.subtitle }}</p>

                  <div v-if="file.strand" class="mt-2.5">
                    <span class="strand-chip">
                      {{ file.strand }}
                    </span>
                  </div>

                  <div class="mt-auto pt-4 flex items-center gap-1.5"
                    :class="file.kind === 'education' ? 'text-accent' : 'text-gold'">
                    <span class="text-xs">▸</span>
                    <span class="text-xs font-serif italic">open file</span>
                  </div>
                </div>
              </div>

              <!-- ── BACK ── -->
              <div class="card-face face-back">
                <!-- Back shimmer -->
                <div class="card-shimmer card-shimmer-gold" />

                <div class="p-6 pt-10 flex flex-col h-full overflow-y-auto">
                  <p class="text-ink-ghost text-[11px] tracking-[0.22em] uppercase font-mono mb-3 leading-none">
                    {{ file.year }}
                  </p>
                  <p class="text-ink-dim text-sm leading-relaxed mb-4 font-serif">{{ file.detail }}</p>

                  <template v-if="file.role">
                    <div class="flex items-center gap-3 mb-2 border-t border-edge pt-3">
                      <span class="text-gold text-[8px]">✦</span>
                      <p class="text-ink-ghost text-[10px] tracking-widest uppercase">{{ file.role }}</p>
                    </div>
                    <ul class="space-y-1.5">
                      <li
                        v-for="task in file.tasks"
                        :key="task"
                        class="text-ink-ghost text-xs flex items-start gap-1.5"
                      >
                        <span class="text-gold shrink-0 mt-0.5">·</span>
                        <span class="font-serif">{{ task }}</span>
                      </li>
                    </ul>
                  </template>

                  <div class="mt-auto pt-4 flex items-center gap-1.5 text-ink-ghost">
                    <span class="text-gold text-xs">◂</span>
                    <span class="text-xs font-serif italic">close file</span>
                  </div>
                </div>
              </div>

            </div><!-- /card-scene -->
          </div><!-- /card-wrap -->
        </div><!-- /grid -->
      </div><!-- /board -->

    </div>
  </section>
</template>

<script setup lang="ts">
interface FileItem {
  year:     string
  title:    string
  subtitle: string
  detail:   string
  kind:     'education' | 'experience'
  colSpan:  1 | 2
  rot:      number
  strand?:  string | null
  role?:    string
  tasks?:   string[]
}

const sectionRef = ref<HTMLElement | null>(null)
const boardRef   = ref<HTMLElement | null>(null)
const cardRefs   = ref<(HTMLElement | null)[]>([])
const visible      = ref(false)
const flipped      = ref<Record<number, boolean>>({})
const threads      = ref<{ d: string; length: number }[]>([])
const threadPoints = ref<{ x: number; y: number }[]>([])
const threadDrawn  = ref(false)

function flip(i: number) {
  flipped.value[i] = !flipped.value[i]
}

const files: FileItem[] = [
  // ── Row 1 ── col-span-2 + col-span-1
  {
    year:     '2026 — Present',
    title:    'Awaiting Training Assignment',
    subtitle: 'Criminology Graduate',
    detail:   'Successfully completed the Bachelor of Science in Criminology program. Currently awaiting official deployment and training assignment to a law enforcement or corrections agency. Prepared for field service.',
    kind:     'experience',
    colSpan:  2,
    rot:      -1.5,
  },
  {
    year:     'Ongoing',
    title:    'Retail Business Owner',
    subtitle: 'Self-Employed',
    detail:   'Manages and operates own retail business alongside academic and professional development pursuits. Develops practical skills in inventory management, customer relations, and day-to-day business operations.',
    kind:     'experience',
    colSpan:  1,
    rot:      2.2,
    role:     'Owner / Proprietor',
    tasks:    [
      'Daily operations & inventory management',
      'Customer service & sales',
    ],
  },
  // ── Row 2 ── col-span-1 + col-span-2
  {
    year:     '2022 — 2026',
    title:    'B.S. Criminology',
    subtitle: 'Davao Oriental State University — Cateel Extension (DOrSU)',
    detail:   'Completed the Bachelor of Science in Criminology program, building expertise in criminal investigation, forensic science, law enforcement administration, and criminological theory.',
    kind:     'education',
    colSpan:  1,
    rot:      -2,
  },
  {
    year:     '2025',
    title:    'Practicum / Internship',
    subtitle: 'Davao Prison and Penal Farm (DAPECOL)',
    detail:   'Completed required practicum hours at the Davao Prison and Penal Farm (DAPECOL), gaining hands-on exposure to corrections administration, inmate management, and institutional security protocols.',
    kind:     'experience',
    colSpan:  2,
    rot:      1.8,
    role:     'Criminology Practicum Intern',
    tasks:    [
      'Assisted in daily corrections and security operations',
      'Observed case monitoring and inmate classification procedures',
      'Participated in institutional security briefings',
    ],
  },
  // ── Row 3 ── Deputy + two training credentials
  {
    year:     '2022 — 2026',
    title:    'Deputy in Operation',
    subtitle: 'Student Officer — DAPECOL',
    detail:   'Served as Deputy in Operation during college — a student-officer post at the Davao Prison and Penal Farm (DAPECOL). Responsibilities included supporting daily institutional operations, maintaining order and discipline, and coordinating with corrections personnel as part of hands-on criminology formation.',
    kind:     'experience',
    colSpan:  2,
    rot:      -1.8,
    role:     'Student Officer / Deputy in Operation',
    tasks:    [
      'Supported daily institutional operations and security routines',
      'Coordinated with corrections staff during assigned duties',
      'Applied criminology principles in live corrections environment',
    ],
  },
  {
    year:     'Graduate',
    title:    'MS1 & MS2',
    subtitle: 'Military Science Training',
    detail:   'Completed MS1 and MS2 — foundational military science courses that develop discipline, leadership, physical fitness, and a strong sense of duty and civic responsibility in student-officers.',
    kind:     'experience',
    colSpan:  1,
    rot:      2.3,
  },
  {
    year:     'Graduate',
    title:    'ARAPT Batch 41 & 42',
    subtitle: 'Training — Batches 41 & 42',
    detail:   'Graduated from ARAPT Batches 41 and 42, completing structured training programs in operations, protocols, and professional standards relevant to criminology and corrections service.',
    kind:     'experience',
    colSpan:  1,
    rot:      -2.1,
  },
  // ── Row 4 ── col-span-1 + col-span-1 + col-span-1
  {
    year:     '2020 — 2022',
    title:    'Senior High School',
    subtitle: 'Cateel National Agricultural High School',
    detail:   'Completed Senior High School at Cateel National Agricultural High School, building the academic foundation for tertiary criminology studies.',
    kind:     'education',
    colSpan:  1,
    rot:      -1.2,
  },
  {
    year:     '2016 — 2020',
    title:    'Junior High School',
    subtitle: 'Cateel National Agricultural High School',
    detail:   'Completed Junior High School education, developing foundational academic and civic skills.',
    kind:     'education',
    colSpan:  1,
    rot:      2.5,
  },
  {
    year:     '2010 — 2016',
    title:    'Elementary Education',
    subtitle: 'San Alfonso Elementary School',
    detail:   'Completed primary education at San Alfonso Elementary School, laying the groundwork for a life of learning and public service.',
    kind:     'education',
    colSpan:  1,
    rot:      -2.8,
  },
]

function computeThreads() {
  const board = boardRef.value
  if (!board || typeof window === 'undefined') return
  if (window.innerWidth < 768) {
    threads.value      = []
    threadPoints.value = []
    return
  }

  const boardRect = board.getBoundingClientRect()

  const pts: { x: number; y: number }[] = []
  for (let i = 0; i < files.length; i++) {
    const el = cardRefs.value[i]
    if (!el) { pts.push({ x: 0, y: 0 }); continue }
    const r = el.getBoundingClientRect()
    pts.push({
      x: r.left - boardRect.left + r.width  / 2,
      y: r.top  - boardRect.top  + r.height / 2,
    })
  }
  threadPoints.value = pts

  const segs: { d: string; length: number }[] = []
  for (let i = 0; i < pts.length - 1; i++) {
    const a = pts[i]!
    const b = pts[i + 1]!
    const mx = (a.x + b.x) / 2
    const my = (a.y + b.y) / 2 + 28  // catenary sag
    const d  = `M ${a.x.toFixed(1)} ${a.y.toFixed(1)} Q ${mx.toFixed(1)} ${my.toFixed(1)} ${b.x.toFixed(1)} ${b.y.toFixed(1)}`
    const dx = b.x - a.x
    const dy = b.y - a.y
    segs.push({ d, length: Math.sqrt(dx * dx + dy * dy) * 1.08 })
  }
  threads.value = segs
}

let resizeTimer: ReturnType<typeof setTimeout> | null = null
let ro: ResizeObserver | null = null

onMounted(() => {
  // Intersection → reveal
  const io = new IntersectionObserver(
    ([entry]) => {
      if (entry?.isIntersecting) {
        visible.value = true
        // Wait for cards to settle then draw threads
        setTimeout(() => {
          computeThreads()
          requestAnimationFrame(() => {
            threadDrawn.value = true
          })
        }, 820)
      }
    },
    { threshold: 0.08 }
  )
  if (sectionRef.value) io.observe(sectionRef.value)

  // ResizeObserver → recompute threads on layout change
  if (boardRef.value) {
    ro = new ResizeObserver(() => {
      if (resizeTimer) clearTimeout(resizeTimer)
      resizeTimer = setTimeout(computeThreads, 160)
    })
    ro.observe(boardRef.value)
  }
})

onUnmounted(() => {
  ro?.disconnect()
})
</script>

<style scoped>
/* ────────────────────────────────────────────────────────────── */
/*  Legend gems                                                    */
/* ────────────────────────────────────────────────────────────── */
.legend-gem {
  display: inline-block;
  width: 10px;
  height: 10px;
  transform: rotate(45deg);
  flex-shrink: 0;
  border-radius: 2px;
}
.legend-edu { background: var(--accent); }
.legend-exp { background: var(--accent-gold); }

/* ────────────────────────────────────────────────────────────── */
/*  Board container                                               */
/* ────────────────────────────────────────────────────────────── */
.board-container {
  position: relative;
  /* Subtle dot grid texture */
  background-image: radial-gradient(circle, rgba(194,145,58,0.07) 1px, transparent 1px);
  background-size: 28px 28px;
  padding: 24px;
  margin: -24px;
  border-radius: 4px;
}

/* ────────────────────────────────────────────────────────────── */
/*  Card wrap — handles outer rotation + reveal                   */
/* ────────────────────────────────────────────────────────────── */
.card-wrap {
  position: relative;
  padding-top: 18px;
  transform: rotate(var(--rot, 0deg));
  transition:
    transform 0.45s cubic-bezier(.2,.8,.2,1),
    opacity   0.65s ease;
}

.card-out {
  opacity: 0;
  transform: translateY(28px) scale(0.94) rotate(0deg);
}
.card-in {
  opacity: 1;
  transform: rotate(var(--rot, 0deg));
}

.card-wrap:hover,
.card-wrap:focus-within {
  transform: rotate(0deg) translateY(-6px) !important;
  z-index: 20;
}
/* Warm gold glow on hover */
.card-wrap:hover .card-scene,
.card-wrap:focus-within .card-scene {
  box-shadow:
    0 16px 48px rgba(194, 145, 58, 0.16),
    0 6px  18px rgba(0, 0, 0, 0.5),
    0 0    0   1px rgba(194, 145, 58, 0.12) inset;
}

@media (max-width: 767px) {
  .card-wrap,
  .card-in {
    transform: rotate(0deg) !important;
  }
  .card-wrap:hover,
  .card-wrap:focus-within {
    transform: translateY(-3px) !important;
  }
}

/* ────────────────────────────────────────────────────────────── */
/*  Jewel (diamond) pin                                           */
/* ────────────────────────────────────────────────────────────── */
.gem-wrap {
  position: absolute;
  top: 0px;
  left: 50%;
  transform: translateX(-50%);
  width: 24px;
  height: 24px;
  z-index: 30;
  pointer-events: none;
  transition: transform 0.3s ease, filter 0.3s ease;
}
.gem {
  position: absolute;
  inset: 2px;
  transform: rotate(45deg);
  border-radius: 3px;
}
.gem-edu {
  background: radial-gradient(circle at 35% 30%, color-mix(in srgb, var(--accent) 60%, white 40%), var(--accent) 70%);
  box-shadow: 0 0 0 2px var(--bg-elevated), 0 3px 12px rgba(47,83,216,0.55), 0 6px 20px rgba(0,0,0,0.45);
}
.gem-exp {
  background: radial-gradient(circle at 35% 30%, color-mix(in srgb, var(--accent-gold) 55%, white 45%), var(--accent-gold) 70%);
  box-shadow: 0 0 0 2px var(--bg-elevated), 0 3px 12px rgba(194,145,58,0.55), 0 6px 20px rgba(0,0,0,0.45);
}
.gem-shine {
  position: absolute;
  top: 4px;
  left: 5px;
  width: 5px;
  height: 5px;
  background: rgba(255,255,255,0.45);
  border-radius: 50%;
  transform: rotate(45deg);
  pointer-events: none;
}
.card-wrap:hover .gem-wrap,
.card-wrap:focus-within .gem-wrap {
  transform: translateX(-50%) scale(1.2) translateY(-1px);
  filter: brightness(1.15);
}

/* ────────────────────────────────────────────────────────────── */
/*  Corner fold                                                    */
/* ────────────────────────────────────────────────────────────── */
.corner-fold {
  position: absolute;
  top: 0;
  right: 0;
  width: 0;
  height: 0;
  border-style: solid;
  border-width: 0 36px 36px 0;
  border-color: transparent rgba(194,145,58,0.65) transparent transparent;
  pointer-events: none;
  z-index: 5;
  filter: drop-shadow(-2px 2px 4px rgba(194,145,58,0.2));
}

/* ────────────────────────────────────────────────────────────── */
/*  Card shimmer                                                   */
/* ────────────────────────────────────────────────────────────── */
.card-shimmer {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 80px;
  background: linear-gradient(180deg, rgba(255,255,255,0.03) 0%, transparent 100%);
  pointer-events: none;
  z-index: 1;
}
.card-shimmer-gold {
  background: linear-gradient(180deg, rgba(194,145,58,0.05) 0%, transparent 100%);
}

/* ────────────────────────────────────────────────────────────── */
/*  Kind stamp — pill style                                        */
/* ────────────────────────────────────────────────────────────── */
.kind-stamp {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 9px;
  letter-spacing: 0.16em;
  padding: 4px 12px;
  border-radius: 999px;
  font-family: var(--font-family-serif);
  font-style: italic;
  width: fit-content;
  line-height: 1.4;
}
.stamp-edu {
  background: rgba(47, 83, 216, 0.1);
  border: 1px solid rgba(47, 83, 216, 0.3);
  color: color-mix(in srgb, var(--accent) 80%, white 20%);
}
.stamp-exp {
  background: rgba(194, 145, 58, 0.08);
  border: 1px solid rgba(194, 145, 58, 0.28);
  color: color-mix(in srgb, var(--accent-gold) 80%, white 20%);
}

/* ────────────────────────────────────────────────────────────── */
/*  Strand chip                                                    */
/* ────────────────────────────────────────────────────────────── */
.strand-chip {
  display: inline-block;
  font-size: 9px;
  padding: 3px 10px;
  border-radius: 999px;
  border: 1px solid var(--border-line);
  color: var(--text-muted);
  letter-spacing: 0.18em;
  text-transform: uppercase;
  font-family: var(--font-family-mono);
}

/* ────────────────────────────────────────────────────────────── */
/*  3-D Flip scene                                                 */
/* ────────────────────────────────────────────────────────────── */
.card-scene {
  position: relative;
  width: 100%;
  transform-style: preserve-3d;
  transition:
    transform 0.65s cubic-bezier(.2,.8,.2,1),
    box-shadow 0.35s ease;
  cursor: pointer;
  border-radius: 8px;
  outline: none;
}
.card-scene:focus-visible {
  outline: 2px solid var(--accent-gold);
  outline-offset: 3px;
}
.card-scene.is-flipped {
  transform: rotateY(180deg);
}

.card-face {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
  background: var(--bg-elevated);
  border: 1px solid var(--border-line);
  border-radius: 8px;
  overflow: hidden;
}

.face-back {
  transform: rotateY(180deg);
  background: var(--bg-surface);
  border-color: rgba(194, 145, 58, 0.22);
}

/* ────────────────────────────────────────────────────────────── */
/*  Gold text helper                                              */
/* ────────────────────────────────────────────────────────────── */
.text-gold { color: var(--accent-gold); }

/* ────────────────────────────────────────────────────────────── */
/*  Reduced-motion overrides                                       */
/* ────────────────────────────────────────────────────────────── */
@media (prefers-reduced-motion: reduce) {
  .card-wrap   { transition: opacity 0.4s ease; }
  .card-scene  { transition: none; }
  .thread-path { transition: none !important; }
  .thread-knot { transition: none !important; }
}
</style>
