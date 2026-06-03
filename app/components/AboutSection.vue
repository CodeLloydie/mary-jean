<template>
  <section id="about" ref="sectionRef" class="py-32 px-8 border-t border-edge bg-surface">
    <div class="max-w-6xl mx-auto">

      <!-- ① Dossier header strip -->
      <div
        :class="[
          'flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-12 pb-6 border-b border-edge transition-all duration-700',
          visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-4'
        ]"
      >
        <p class="font-mono text-ink-ghost text-xs tracking-[0.35em] uppercase">01 / Profile</p>
        <div class="flex items-center gap-4 font-mono text-xs text-ink-ghost tracking-widest">
          <span class="opacity-50">FILE NO.</span>
          <span class="text-ink-dim">████&#8209;██</span>
          <span class="w-px h-3 bg-edge inline-block shrink-0"></span>
          <span class="flex items-center gap-2">
            <span :class="['status-dot', { 'is-pulsing': visible }]"></span>
            <span class="text-gold uppercase tracking-widest">Status: Active</span>
          </span>
        </div>
      </div>

      <!-- ② Two-column body -->
      <div class="grid lg:grid-cols-[1.15fr_0.85fr] gap-16 mb-16">

        <!-- Left: Subject brief -->
        <div
          :class="[
            'transition-all duration-700 delay-100',
            visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'
          ]"
        >
          <p class="font-mono text-xs text-ink-ghost tracking-[0.35em] uppercase mb-4">Subject —</p>

          <!-- Multi-role list -->
          <div class="mb-10 space-y-2">
            <p
              v-for="(role, i) in roles"
              :key="role.label"
              :class="[
                'font-mono text-xs tracking-widest transition-all duration-500',
                role.accent ? 'text-gold italic font-serif text-sm' : 'text-ink-ghost',
                visible ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-2'
              ]"
              :style="{ transitionDelay: visible ? `${i * 90}ms` : '0ms' }"
            >
              <span class="opacity-35 mr-2 not-italic font-mono">—</span>{{ role.label }}
            </p>
          </div>

          <!-- Redacted headline — gold bars wipe away to reveal text -->
          <h2 class="font-display font-light tracking-tight leading-[1.08] text-5xl sm:text-6xl mb-12">
            <span
              :class="['redact-line', { revealed: visible }]"
              :style="{ transitionDelay: visible ? '220ms' : '0ms' }"
            >Every case,</span><br />
            <span
              :class="['redact-line text-ink-dim', { revealed: visible }]"
              :style="{ transitionDelay: visible ? '410ms' : '0ms' }"
            >every challenge,</span><br />
            <span
              :class="['redact-line', { revealed: visible }]"
              :style="{ transitionDelay: visible ? '600ms' : '0ms' }"
            >every honest deal.</span>
          </h2>

          <!-- Annotated paragraphs — italic serif + warm gold margin rule -->
          <div
            :class="[
              'border-l border-gold pl-6 mb-8 py-1 transition-all duration-700 warm-block',
              visible ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-3'
            ]"
            :style="{ transitionDelay: visible ? '700ms' : '0ms' }"
          >
            <p class="font-serif italic text-ink-dim leading-loose text-lg">
              Mary Jean R. Sumambot is a fresh criminology graduate who steps toward every case with steady nerve — ready to take on whatever criminal investigation and analysis ask of her. During her studies she served as a Deputy in Operation, a student-officer role that sharpened her instincts for discipline, leadership, and institutional service.
            </p>
          </div>

          <div
            :class="[
              'border-l border-gold pl-6 py-1 transition-all duration-700 warm-block',
              visible ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-3'
            ]"
            :style="{ transitionDelay: visible ? '860ms' : '0ms' }"
          >
            <p class="font-serif italic text-ink-dim leading-loose text-lg">
              Alongside her path in forensics she runs a small retail business — open to every honest, lawful opportunity to trade, build, and grow.
            </p>
          </div>
        </div>

        <!-- Right: Forensic ledger -->
        <div
          :class="[
            'transition-all duration-700 delay-300',
            visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'
          ]"
        >
          <div class="ledger-card border border-edge bg-elevated">
            <!-- Ledger header -->
            <div class="px-6 py-4 border-b border-edge flex items-center gap-3">
              <span class="inline-block w-px h-4 bg-gold shrink-0"></span>
              <p class="font-mono text-xs text-ink-ghost tracking-[0.3em] uppercase">Data Ledger</p>
            </div>

            <!-- Stat rows -->
            <div class="divide-y divide-edge">
              <div
                v-for="(stat, i) in stats"
                :key="stat.label"
                class="px-6 py-5 flex items-center justify-between gap-4 group hover:bg-surface transition-colors duration-200"
              >
                <div class="flex items-center gap-3 min-w-0">
                  <span
                    :class="[
                      'font-mono text-[10px] tracking-widest shrink-0 border px-1.5 py-0.5 leading-none',
                      stat.domain === 'ACA' ? 'text-ink-ghost border-edge'   :
                      stat.domain === 'EXP' ? 'text-accent border-accent'    :
                                              'text-gold border-gold'
                    ]"
                  >{{ stat.domain }}</span>
                  <p class="font-mono text-xs text-ink-ghost group-hover:text-ink tracking-widest uppercase transition-colors duration-200 truncate">
                    {{ stat.label }}
                  </p>
                </div>
                <p class="font-display text-3xl font-light text-gold tabular-nums shrink-0">
                  {{ displayValues[i] }}
                </p>
              </div>
            </div>
          </div>

          <!-- Ledger footnote -->
          <p class="font-serif italic text-ink-ghost mt-4 text-sm opacity-40">
            — figures verified as of record date
          </p>
        </div>

      </div>

      <!-- ③ Footer: evidence tags + consultation status -->
      <div
        :class="[
          'border-t border-edge pt-8 flex flex-wrap items-center gap-4 justify-between transition-all duration-700 delay-500',
          visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-4'
        ]"
      >
        <!-- Evidence tags -->
        <div class="flex flex-wrap gap-3">
          <span
            v-for="tag in tags"
            :key="tag"
            class="font-mono px-3 py-1.5 border border-edge text-ink-ghost text-xs tracking-widest uppercase hover:border-accent hover:text-ink transition-colors duration-200 cursor-default"
          >#{{ tag.replace(' ', '-') }}</span>
        </div>

        <!-- Status pills — dual availability -->
        <div class="flex flex-wrap gap-3 shrink-0">
          <div class="consultation-pill flex items-center gap-2.5 px-4 py-2 border border-gold font-mono text-xs tracking-widest uppercase text-gold">
            <span :class="['status-dot status-dot--gold', { 'is-pulsing': visible }]"></span>
            Open to Opportunities
          </div>
          <div class="store-pill flex items-center gap-2.5 px-4 py-2 border border-accent font-mono text-xs tracking-widest uppercase text-accent">
            <span :class="['status-dot', { 'is-pulsing': visible }]"></span>
            Store: Open
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
const sectionRef = ref<HTMLElement | null>(null)
const visible = ref(false)

const roles = [
  { label: 'Criminology Graduate',                 accent: false },
  { label: 'Aspiring Criminologist',               accent: false },
  { label: 'Deputy in Operation — College Officer', accent: false },
  { label: 'Small-Business Owner',                 accent: true  },
]

const tags = ['Criminology', 'Criminal-Law', 'Philippines', 'Corrections', 'Leadership', 'Retail', 'Small-Business']

const stats = [
  { value: '2026',   label: 'Year Graduated',    domain: 'ACA' },
  { value: '3',      label: 'Seminars Attended', domain: 'ACA' },
  { value: '1',      label: 'Internships',        domain: 'EXP' },
  { value: '3',      label: 'Trainings',          domain: 'EXP' },
  { value: '1',      label: 'Store Branches',     domain: 'RET' },
]

const SCRAMBLE = '0123456789█▓░▒'
const displayValues = ref<string[]>(stats.map(() => '████'))

function scrambleStat(index: number, target: string, startDelay: number) {
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (prefersReduced) {
    displayValues.value[index] = target
    return
  }
  setTimeout(() => {
    const duration = 750
    const t0 = performance.now()
    function tick(now: number) {
      const p = Math.min((now - t0) / duration, 1)
      if (p < 1) {
        const fixed = Math.floor(p * target.length)
        let out = target.slice(0, fixed)
        for (let j = fixed; j < target.length; j++) {
          out += SCRAMBLE[Math.floor(Math.random() * SCRAMBLE.length)]
        }
        displayValues.value[index] = out
        requestAnimationFrame(tick)
      } else {
        displayValues.value[index] = target
      }
    }
    requestAnimationFrame(tick)
  }, startDelay)
}

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry?.isIntersecting) {
        visible.value = true
        stats.forEach((stat, i) => {
          scrambleStat(i, stat.value, 500 + i * 180)
        })
      }
    },
    { threshold: 0.2 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})
</script>

<style scoped>
/* ── Redact-wipe reveal ────────────────────────────────────────────── */
/* Gold bar covers each headline word; wipes right→gone on scroll-in  */
.redact-line {
  position: relative;
  display: inline-block;
}
.redact-line::after {
  content: '';
  position: absolute;
  inset: 1px -6px;
  background: var(--accent-gold);
  transform-origin: right center;
  transform: scaleX(1);
  transition: transform 0.7s cubic-bezier(0.76, 0, 0.24, 1);
}
.redact-line.revealed::after {
  transform: scaleX(0);
}

/* ── Status dot ───────────────────────────────────────────────────── */
.status-dot {
  display: inline-block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: var(--accent);
  flex-shrink: 0;
}
.status-dot--gold {
  background-color: var(--accent-gold);
}
.status-dot.is-pulsing {
  animation: pulse-blue 2.2s ease-in-out infinite;
}
.status-dot--gold.is-pulsing {
  animation: pulse-gold 2.2s ease-in-out infinite;
}

@keyframes pulse-blue {
  0%, 100% { opacity: 1; box-shadow: 0 0 0 0 rgba(47, 83, 216, 0.55); }
  55%       { opacity: 0.75; box-shadow: 0 0 0 5px rgba(47, 83, 216, 0); }
}
@keyframes pulse-gold {
  0%, 100% { opacity: 1; box-shadow: 0 0 0 0 rgba(194, 145, 58, 0.55); }
  55%       { opacity: 0.75; box-shadow: 0 0 0 5px rgba(194, 145, 58, 0); }
}

/* ── Ledger card — subtle gold ambient glow ───────────────────────── */
.ledger-card {
  box-shadow: 0 0 40px rgba(194, 145, 58, 0.06), 0 0 0 0 transparent;
}

/* ── Warm paragraph block tint ────────────────────────────────────── */
.warm-block {
  background-color: rgba(194, 145, 58, 0.03);
}

/* ── Status pill backgrounds ──────────────────────────────────────── */
.consultation-pill {
  background-color: rgba(194, 145, 58, 0.07);
}
.store-pill {
  background-color: rgba(47, 83, 216, 0.07);
}

/* ── Reduce motion ────────────────────────────────────────────────── */
@media (prefers-reduced-motion: reduce) {
  .redact-line::after    { display: none; }
  .status-dot.is-pulsing { animation: none; }
}
</style>
