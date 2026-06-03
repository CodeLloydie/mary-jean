<template>
  <section id="specializations" ref="sectionRef" class="py-32 px-8 border-t border-edge bg-page">
    <div class="max-w-6xl mx-auto">

      <div :class="['transition-all duration-700', visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8']">
        <p class="text-ink-ghost text-sm tracking-[0.3em] uppercase mb-5">02 — Specializations</p>
        <h2 class="text-ink text-4xl sm:text-5xl font-light tracking-tight mb-6 font-serif">
          Areas of Expertise
        </h2>
        <p class="text-ink-ghost text-sm mb-16">
          [Placeholder — Brief statement on the client's areas of professional focus and methodology.]
        </p>
      </div>

      <div class="space-y-12">
        <div
          v-for="(cat, ci) in categories"
          :key="cat.name"
          :class="['transition-all duration-700', visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8']"
          :style="{ transitionDelay: visible ? `${ci * 100}ms` : '0ms' }"
        >
          <div class="flex items-center gap-3 mb-5">
            <span class="w-2 h-2 rounded-full shrink-0 bg-accent" />
            <span class="text-xs tracking-[0.25em] uppercase font-medium text-accent">{{ cat.name }}</span>
            <div class="flex-1 h-px bg-edge" />
          </div>

          <div class="grid grid-cols-2 md:grid-cols-4 gap-3">
            <div
              v-for="(brick, bi) in cat.items"
              :key="brick.name"
              :class="['transition-all duration-700', visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8']"
              :style="{ transitionDelay: visible ? `${ci * 100 + bi * 60}ms` : '0ms' }"
            >
              <div class="spec-brick p-4 flex flex-col items-center gap-3 cursor-default select-none transition-all duration-200 hover:-translate-y-1">
                <div class="w-12 h-12 flex items-center justify-center">
                  <Icon :icon="brick.icon" width="34" height="34" class="text-accent" />
                </div>
                <p class="text-center text-xs font-medium leading-tight text-ink-dim">{{ brick.name }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup lang="ts">
import { Icon } from '@iconify/vue'

const sectionRef = ref<HTMLElement | null>(null)
const visible = ref(false)

const categories = [
  {
    name: 'Forensic Science',
    items: [
      { name: 'Crime Scene Analysis',  icon: 'mdi:magnify-scan' },
      { name: 'Physical Evidence',      icon: 'ph:fingerprint' },
      { name: 'Laboratory Methods',     icon: 'mdi:flask-outline' },
      { name: 'Documentation',          icon: 'mdi:camera-outline' },
    ]
  },
  {
    name: 'Criminal Investigation',
    items: [
      { name: 'Case Building',         icon: 'mdi:briefcase-search-outline' },
      { name: 'Suspect Profiling',     icon: 'mdi:account-search-outline' },
      { name: 'Interview Techniques',  icon: 'mdi:comment-question-outline' },
      { name: 'Surveillance',          icon: 'mdi:eye-outline' },
    ]
  },
  {
    name: 'Criminal Law & Justice',
    items: [
      { name: 'Legal Procedure',   icon: 'mdi:gavel' },
      { name: 'Court Testimony',   icon: 'mdi:scale-balance' },
      { name: 'Criminal Code',     icon: 'ph:book-open' },
      { name: 'Rights & Ethics',   icon: 'mdi:shield-check-outline' },
    ]
  },
  {
    name: 'Crime Analysis',
    items: [
      { name: 'Pattern Recognition', icon: 'mdi:chart-line' },
      { name: 'Geo-mapping',         icon: 'mdi:map-marker-path' },
      { name: 'Data Analysis',       icon: 'mdi:database-search-outline' },
      { name: 'Crime Prediction',    icon: 'mdi:chart-scatter-plot' },
    ]
  },
  {
    name: 'Forensic Psychology',
    items: [
      { name: 'Criminal Behavior',  icon: 'mdi:brain' },
      { name: 'Offender Profiling', icon: 'ph:head-circuit' },
      { name: 'Mental State Eval',  icon: 'mdi:head-cog-outline' },
    ]
  },
  {
    name: 'Victimology',
    items: [
      { name: 'Victim Assessment',   icon: 'mdi:account-heart-outline' },
      { name: 'Trauma Response',     icon: 'mdi:hand-heart-outline' },
      { name: 'Restorative Justice', icon: 'mdi:handshake-outline' },
    ]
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
.spec-brick {
  border: 1px solid var(--border-line);
  background-color: var(--bg-elevated);
}
.spec-brick:hover {
  border-color: var(--accent);
  background-color: var(--accent-soft);
}
</style>
