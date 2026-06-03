<template>
  <section id="casework" ref="sectionRef" class="py-32 px-8 border-t border-edge bg-surface">
    <div class="max-w-6xl mx-auto">

      <div :class="['transition-all duration-700', visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8']">
        <p class="text-ink-ghost text-sm tracking-[0.3em] uppercase mb-5">03 — Casework</p>
        <div class="flex items-end justify-between mb-20">
          <h2 class="text-ink text-4xl sm:text-5xl font-light tracking-tight font-serif">Selected Casework</h2>
          <span class="text-ink-ghost text-sm tracking-widest uppercase hidden sm:block">More cases coming</span>
        </div>
      </div>

      <div class="grid md:grid-cols-2 gap-px bg-edge">
        <div
          v-for="(item, pi) in cases"
          :key="item.title"
          :class="[
            'bg-page group transition-all duration-700 hover:bg-surface flex flex-col',
            visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8'
          ]"
          :style="{ transitionDelay: visible ? `${pi * 100}ms` : '0ms' }"
        >
          <!-- Case thumbnail / placeholder -->
          <div class="aspect-video bg-elevated border-b border-edge relative overflow-hidden flex items-center justify-center">
            <div class="flex flex-col items-center gap-2 opacity-30">
              <svg class="w-10 h-10 text-ink-ghost" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z" />
              </svg>
              <span class="text-ink-ghost text-xs tracking-widest uppercase">Case File</span>
            </div>
            <!-- [Replace with: <img :src="item.image" :alt="item.title" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" />] -->
            <div class="absolute inset-0 bg-page opacity-0 group-hover:opacity-10 transition-opacity duration-300" />
            <!-- Status badge -->
            <span
              v-if="item.status"
              class="absolute top-3 left-3 px-2 py-1 text-xs tracking-widest uppercase border border-edge text-accent"
              style="background: var(--accent-soft);"
            >
              ⬤ {{ item.status }}
            </span>
          </div>

          <div class="p-8 flex flex-col flex-1">
            <div class="flex items-start justify-between mb-4">
              <h3 class="text-ink text-lg font-medium tracking-wide font-serif">{{ item.title }}</h3>
              <span class="text-ink-ghost text-sm ml-3 shrink-0">{{ String(pi + 1).padStart(2, '0') }}</span>
            </div>
            <p class="text-ink-ghost text-sm leading-relaxed mb-5 flex-1">{{ item.description }}</p>
            <div class="flex flex-wrap gap-2 mb-6">
              <span
                v-for="tag in item.tags"
                :key="tag"
                class="px-3 py-1 bg-elevated text-ink-dim text-sm tracking-wide border border-edge"
              >{{ tag }}</span>
            </div>
            <div class="flex gap-6">
              <a
                v-if="item.reportUrl"
                :href="item.reportUrl"
                target="_blank"
                rel="noopener"
                class="text-ink-dim hover:text-accent text-sm tracking-widest uppercase transition-colors"
              >View Report</a>
              <a
                v-if="item.researchUrl"
                :href="item.researchUrl"
                target="_blank"
                rel="noopener"
                class="text-ink-dim hover:text-accent text-sm tracking-widest uppercase transition-colors"
              >Research</a>
            </div>
          </div>
        </div>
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
