<template>
  <!-- Backdrop -->
  <Transition name="backdrop">
    <div v-if="modelValue" class="fixed inset-0 z-50 flex items-center justify-center p-6"
      @click.self="$emit('update:modelValue', false)">
      <!-- Dim layer -->
      <div class="absolute inset-0 bg-black/70 backdrop-blur-sm" @click="$emit('update:modelValue', false)" />

      <!-- X button -->
      <button
        class="absolute top-6 right-6 z-10 w-10 h-10 flex items-center justify-center border border-edge text-ink-ghost hover:text-ink hover:border-accent transition-colors duration-200"
        @click="$emit('update:modelValue', false)" aria-label="Close ID card">
        <svg class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1.5">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>

      <!-- Card scene -->
      <div class="relative z-10 card-scene" @click="flipped = !flipped">
        <div :class="['card-inner', { flipped }]">

          <!-- FRONT -->
          <div class="card-face card-front glass-card">
            <div class="flex flex-col items-center justify-between h-full py-10 px-10">
              <!-- Badge / logo placeholder -->
              <div class="flex-1 flex items-center justify-center">
                <div class="w-28 h-28 rounded-full border border-white/15 flex items-center justify-center">
                  <!-- [Replace with client logo: <img src="~/assets/imgs/logo.png" alt="Logo" class="w-24 h-24 object-contain opacity-90" />] -->
                  <svg class="w-14 h-14 text-white/30" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="0.75">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z" />
                  </svg>
                </div>
              </div>
              <!-- Name bottom -->
              <div class="text-center">
                <p class="text-white/90 text-xl font-medium tracking-[0.2em] uppercase font-serif">Mary Jean R. Sumambot</p>
                <p class="text-white/40 text-sm tracking-widest uppercase mt-1">Criminologist</p>
              </div>
            </div>
            <span class="absolute bottom-3 right-4 text-white/20 text-xs tracking-widest">flip →</span>
          </div>

          <!-- BACK -->
          <div class="card-face card-back glass-card">
            <div class="flex h-full">
              <div class="w-px bg-white/10 shrink-0" />
              <div class="flex-1 flex flex-col justify-between py-8 px-8">
                <!-- Top: name + title -->
                <div>
                  <p class="text-white/90 text-xl font-medium tracking-[0.2em] uppercase font-serif">Mary Jean R. Sumambot</p>
                  <p class="text-white/40 text-sm tracking-widest uppercase mt-1">Criminologist · Forensic Specialist</p>
                </div>

                <!-- Divider -->
                <div class="w-full h-px bg-white/10" />

                <!-- Contact details -->
                <ul class="space-y-3">
                  <li v-for="c in contacts" :key="c.label" class="flex items-center gap-3">
                    <span class="text-white/30 text-xs w-4" v-html="c.icon" />
                    <span class="text-white/70 text-sm tracking-wide">{{ c.value }}</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>

        </div>
      </div>

      <!-- Hint text -->
      <p class="absolute bottom-8 text-ink-ghost text-sm tracking-widest z-10">Click card to flip</p>
    </div>
  </Transition>
</template>

<script setup lang="ts">
defineProps<{ modelValue: boolean }>()
defineEmits<{ 'update:modelValue': [val: boolean] }>()

const flipped = ref(false)

const contacts = [
  { label: 'Email',  icon: '@',  value: '[client@email.com]' },
  { label: 'Phone',  icon: '#',  value: '[+63 XXX XXX XXXX]' },
  { label: 'Office', icon: '⌥',  value: '[Office / Agency address]' },
]
</script>

<style scoped>
.card-scene {
  width: 580px;
  height: 320px;
  perspective: 1200px;
  cursor: pointer;
}

.card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
  transition: transform 0.7s cubic-bezier(0.4, 0, 0.2, 1);
}

.card-inner.flipped {
  transform: rotateY(180deg);
}

.card-face {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}

.card-back {
  transform: rotateY(180deg);
}

.glass-card {
  background: var(--accent-soft);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.07);
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.03) inset,
    0 24px 60px rgba(0, 0, 0, 0.6);
}

.backdrop-enter-active,
.backdrop-leave-active {
  transition: opacity 0.3s ease;
}

.backdrop-enter-from,
.backdrop-leave-to {
  opacity: 0;
}
</style>
