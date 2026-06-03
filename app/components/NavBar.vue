<template>
  <header
    :class="[
      'fixed top-0 left-0 right-0 z-50 transition-all duration-500',
      scrolled ? 'backdrop-blur border-b' : 'bg-transparent'
    ]"
    :style="scrolled ? { backgroundColor: 'var(--nav-bg)', borderColor: 'var(--border-line)' } : {}"
  >
    <nav class="max-w-6xl mx-auto px-8 h-24 flex items-center justify-between">
      <a href="#hero" class="hover:opacity-80 transition-opacity">
        <span class="text-xl font-bold tracking-widest" :style="{ color: 'var(--text-primary)' }">MJS</span>
      </a>

      <ul class="hidden md:flex items-center gap-10">
        <li v-for="link in links" :key="link.href">
          <a
            :href="link.href"
            class="text-sm tracking-widest uppercase transition-colors duration-200"
            :style="{ color: 'var(--text-muted)' }"
            @mouseenter="e => (e.target as HTMLElement).style.color = 'var(--text-primary)'"
            @mouseleave="e => (e.target as HTMLElement).style.color = 'var(--text-muted)'"
          >{{ link.label }}</a>
        </li>
      </ul>

      <div class="flex items-center gap-2">
        <!-- Contact CTA -->
        <a
          :href="mailtoHref"
          class="hidden sm:inline-flex items-center px-5 py-2.5 text-sm tracking-widest uppercase font-medium rounded-full transition-opacity duration-200 hover:opacity-80"
          :style="{ backgroundColor: 'var(--text-primary)', color: 'var(--bg-base)' }"
        >Contact</a>

        <!-- Hamburger -->
        <button
          class="md:hidden flex flex-col gap-1.5 p-1"
          @click="menuOpen = !menuOpen"
          aria-label="Toggle menu"
        >
          <span :class="['block w-6 h-px transition-all duration-300', menuOpen ? 'rotate-45 translate-y-2' : '']" :style="{ backgroundColor: 'var(--text-muted)' }" />
          <span :class="['block w-6 h-px transition-all duration-300', menuOpen ? 'opacity-0' : '']" :style="{ backgroundColor: 'var(--text-muted)' }" />
          <span :class="['block w-6 h-px transition-all duration-300', menuOpen ? '-rotate-45 -translate-y-2' : '']" :style="{ backgroundColor: 'var(--text-muted)' }" />
        </button>
      </div>
    </nav>

    <Transition name="slide">
      <div v-if="menuOpen" class="md:hidden border-t px-8 py-6" :style="{ backgroundColor: 'var(--bg-surface)', borderColor: 'var(--border-line)' }">
        <ul class="flex flex-col gap-6">
          <li v-for="link in links" :key="link.href">
            <a
              :href="link.href"
              class="text-sm tracking-widest uppercase transition-colors"
              :style="{ color: 'var(--text-muted)' }"
              @click="menuOpen = false"
            >{{ link.label }}</a>
          </li>
          <li>
            <a
              :href="mailtoHref"
              class="inline-flex items-center px-5 py-2.5 text-sm tracking-widest uppercase font-medium rounded-full transition-opacity duration-200 hover:opacity-80"
              :style="{ backgroundColor: 'var(--text-primary)', color: 'var(--bg-base)' }"
              @click="menuOpen = false"
            >Contact</a>
          </li>
        </ul>
      </div>
    </Transition>
  </header>
</template>

<script setup lang="ts">
const scrolled = ref(false)
const menuOpen = ref(false)
const mailtoHref = `mailto:[client@email.com]?subject=${encodeURIComponent('Consultation Inquiry')}`

const links = [
  { href: '#about',       label: 'Profile' },
  { href: '#casework',    label: 'Casework' },
  { href: '#credentials',     label: 'Credentials' },
]

onMounted(() => {
  window.addEventListener('scroll', () => { scrolled.value = window.scrollY > 20 })
})
</script>

<style scoped>
.slide-enter-active,
.slide-leave-active { transition: all 0.25s ease; }
.slide-enter-from,
.slide-leave-to { opacity: 0; transform: translateY(-8px); }
</style>
