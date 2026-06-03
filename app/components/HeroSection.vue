<template>
  <section class="glam-hero" ref="heroRef">

    <!-- Drifting sparkle particles -->
    <canvas ref="canvasRef" class="glam-canvas" />

    <!-- Animated film grain -->
    <div class="glam-grain" aria-hidden="true" />

    <!-- Radial bloom glow behind portrait -->
    <div class="glam-bloom" aria-hidden="true" />

    <!-- Edge vignette -->
    <div class="glam-vignette" aria-hidden="true" />

    <!-- Custom cursor ring (desktop only) -->
    <div ref="cursorRef" class="glam-cursor" aria-hidden="true" />

    <!-- ── Centered composition ────────────────────────────────────── -->
    <div class="glam-comp">

      <!-- Floating corner stats -->
      <div class="glam-stat glam-stat--tl">
        <span class="stat-label">est.</span>
        <span class="stat-val">2004</span>
      </div>
      <div class="glam-stat glam-stat--tr">
        <span class="stat-label">based</span>
        <span class="stat-val">Philippines</span>
      </div>
      <div class="glam-stat glam-stat--bl">
        <span class="stat-label">focus</span>
        <span class="stat-val">[Discipline]</span>
      </div>
      <div class="glam-stat glam-stat--br">
        <span class="stat-label">craft</span>
        <span class="stat-val">Criminal Justice</span>
      </div>

      <!-- Top name line — letters stagger-reveal on load -->
      <div class="glam-name glam-name--top" aria-hidden="true">
        <span
          v-for="(ch, i) in topChars"
          :key="'t' + i"
          class="glam-char"
          :style="`animation-delay: ${0.25 + i * 0.07}s`"
        >{{ ch === ' ' ? ' ' : ch }}</span>
      </div>

      <!-- Portrait — arch frame, float, tilt on pointer, shine on hover -->
      <div
        ref="portraitWrapRef"
        class="glam-portrait-wrap"
        @mouseenter="onPortraitEnter"
        @mouseleave="onPortraitLeave"
      >
        <div ref="portraitRef" class="glam-portrait">
          <img
            src="/imgs/2129018f-efab-4a26-9f12-e21073752b0e.jpeg"
            alt="Mary Jean S. Sumambot"
            class="glam-portrait-img"
          />
          <!-- Shine sweep on hover -->
          <div class="glam-shine" />
        </div>
        <!-- Atmospheric glow ring -->
        <div class="glam-portrait-glow" aria-hidden="true" />
      </div>

      <!-- Bottom name line — stagger-reveal offset after top line -->
      <div class="glam-name glam-name--bot" aria-hidden="true">
        <span
          v-for="(ch, i) in bottomChars"
          :key="'b' + i"
          class="glam-char"
          :style="`animation-delay: ${0.25 + (topChars.length + 1 + i) * 0.07}s`"
        >{{ ch === ' ' ? ' ' : ch }}</span>
      </div>

      <!-- Screen-reader accessible full name -->
      <span class="sr-only">Mary Jean S. Sumambot</span>

      <!-- Tagline -->
      <p class="glam-tagline">
        <em>no pain no glory</em>
      </p>

      <!-- CTA — magnetic hover, fill transition -->
      <a ref="ctaRef" href="#about" class="glam-cta">
        <span class="glam-cta-label">Discover Her Story</span>
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" class="glam-cta-arrow" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" d="M17.25 8.25L21 12m0 0l-3.75 3.75M21 12H3" />
        </svg>
      </a>

    </div>

  </section>
</template>

<script setup lang="ts">

// ── Name split ────────────────────────────────────────────────────
const topName    = 'MARY JEAN'
const bottomName = 'SUMAMBOT'
const topChars    = topName.split('')
const bottomChars = bottomName.split('')

// ── Template refs ────────────────────────────────────────────────
const heroRef         = ref<HTMLElement | null>(null)
const canvasRef       = ref<HTMLCanvasElement | null>(null)
const cursorRef       = ref<HTMLElement | null>(null)
const portraitWrapRef = ref<HTMLElement | null>(null)
const portraitRef     = ref<HTMLElement | null>(null)
const ctaRef          = ref<HTMLElement | null>(null)

// ── Portrait shine sweep on hover ────────────────────────────────
function onPortraitEnter() {
  const shine = portraitRef.value?.querySelector<HTMLElement>('.glam-shine')
  if (shine) { shine.classList.remove('glam-shine--done'); shine.classList.add('glam-shine--active') }
}
function onPortraitLeave() {
  const shine = portraitRef.value?.querySelector<HTMLElement>('.glam-shine')
  if (shine) { shine.classList.remove('glam-shine--active'); shine.classList.add('glam-shine--done') }
}

// ── All motion (canvas + cursor + tilt + magnetic) ───────────────
onMounted(() => {
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const isTouch = window.matchMedia('(hover: none)').matches

  // ── 1. Canvas — drifting sparkle/petal particles ──────────────
  const canvas = canvasRef.value
  if (canvas) {
    const ctx = canvas.getContext('2d')!
    let W = 0, H = 0, canvasRaf = 0, t = 0

    type Particle = {
      x: number; y: number; vx: number; vy: number
      size: number; alpha: number; alphaDir: number; color: string
    }

    const COLORS = ['#c2913a', '#4169e1', '#7da0f0', '#e0c074', '#3f63ea']
    const COUNT  = reduced ? 0 : 36

    function mkPt(atBottom = false): Particle {
      return {
        x: Math.random() * W,
        y: atBottom ? H + 10 + Math.random() * 40 : Math.random() * H,
        vx: (Math.random() - 0.5) * 0.22,
        vy: -(0.22 + Math.random() * 0.45),
        size: 0.8 + Math.random() * 2.4,
        alpha: 0.06 + Math.random() * 0.44,
        alphaDir: Math.random() > 0.5 ? 1 : -1,
        color: COLORS[Math.floor(Math.random() * COLORS.length)]!,
      }
    }

    const pts: Particle[] = []

    function resize() {
      W = canvas.width  = canvas.offsetWidth
      H = canvas.height = canvas.offsetHeight
      pts.length = 0
      for (let i = 0; i < COUNT; i++) pts.push(mkPt(false))
    }

    function canvasTick() {
      ctx.clearRect(0, 0, W, H)
      t += 0.008
      for (const p of pts) {
        p.x  += p.vx + Math.sin(t + p.y * 0.018) * 0.12
        p.y  += p.vy
        p.alpha += p.alphaDir * 0.005
        if (p.alpha > 0.58) p.alphaDir = -1
        if (p.alpha < 0.04) p.alphaDir =  1
        if (p.y < -20) { const n = mkPt(true); p.x = n.x; p.y = n.y; p.vx = n.vx; p.vy = n.vy; p.size = n.size; p.color = n.color }
        const hex = Math.round(p.alpha * 255).toString(16).padStart(2, '0')
        ctx.beginPath()
        ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2)
        ctx.fillStyle = p.color + hex
        ctx.fill()
      }
      canvasRaf = requestAnimationFrame(canvasTick)
    }

    resize()
    canvasTick()

    const ro = new ResizeObserver(resize)
    ro.observe(canvas)
    onUnmounted(() => { cancelAnimationFrame(canvasRaf); ro.disconnect() })
  }

  // ── 2. Pointer: cursor ring + portrait 3D tilt + magnetic CTA ─
  if (!isTouch && !reduced) {
    const cursor  = cursorRef.value
    if (cursor) cursor.style.opacity = '1'

    let cx = -80, cy = -80
    let tcx = -80, tcy = -80
    let tiltX = 0, tiltY = 0
    let ttiltX = 0, ttiltY = 0
    let magX = 0, magY = 0
    let tmagX = 0, tmagY = 0
    let cScale = 1, tcScale = 1
    let ptrRaf = 0

    const lerp = (a: number, b: number, t: number) => a + (b - a) * t

    function onMove(e: PointerEvent) {
      tcx = e.clientX
      tcy = e.clientY
      tcScale = 1

      const pw = portraitRef.value
      if (pw) {
        const r   = pw.getBoundingClientRect()
        const pcx = r.left + r.width  / 2
        const pcy = r.top  + r.height / 2
        ttiltX = Math.max(-1, Math.min(1, (e.clientY - pcy) / (r.height * 0.55)))
        ttiltY = Math.max(-1, Math.min(1, (e.clientX - pcx) / (r.width  * 0.55)))
        if (Math.hypot(e.clientX - pcx, e.clientY - pcy) < r.width) tcScale = 1.55
      }

      const cta = ctaRef.value
      if (cta) {
        const r   = cta.getBoundingClientRect()
        const ccx = r.left + r.width  / 2
        const ccy = r.top  + r.height / 2
        const dx  = e.clientX - ccx
        const dy  = e.clientY - ccy
        const str = Math.max(0, 1 - Math.hypot(dx, dy) / 130)
        tmagX = dx * str * 0.38
        tmagY = dy * str * 0.38
        if (str > 0.25) tcScale = 1.75
      }
    }

    function ptrLoop() {
      cx     = lerp(cx,    tcx,    0.11)
      cy     = lerp(cy,    tcy,    0.11)
      tiltX  = lerp(tiltX, ttiltX, 0.07)
      tiltY  = lerp(tiltY, ttiltY, 0.07)
      magX   = lerp(magX,  tmagX,  0.14)
      magY   = lerp(magY,  tmagY,  0.14)
      cScale = lerp(cScale, tcScale, 0.10)

      if (cursor) {
        const s = 32
        cursor.style.transform = `translate(${cx - s/2}px, ${cy - s/2}px) scale(${cScale})`
      }
      const portrait = portraitRef.value
      if (portrait) {
        portrait.style.transform =
          `perspective(700px) rotateX(${tiltX * -10}deg) rotateY(${tiltY * 13}deg) translateZ(0)`
      }
      const cta = ctaRef.value
      if (cta) cta.style.translate = `${magX}px ${magY}px`

      ptrRaf = requestAnimationFrame(ptrLoop)
    }

    window.addEventListener('pointermove', onMove, { passive: true })
    ptrLoop()

    onUnmounted(() => {
      window.removeEventListener('pointermove', onMove)
      cancelAnimationFrame(ptrRaf)
    })
  }
})
</script>

<style scoped>
/* ── Hero-local design tokens ────────────────────────────────────── */
.glam-hero {
  --h-bg:        #0a0e1a;
  --h-ink:       #eef1fb;
  --h-ink-dim:   #b4bdd6;
  --h-ink-ghost: #5a6b94;
  --h-gold:      #c2913a;
  --h-blue:      #4169e1;
  --h-glow-bl:   rgba(65, 105, 225, 0.24);
  --h-glow-gd:   rgba(194, 145, 58, 0.16);
  --h-surface:   rgba(10, 18, 40, 0.75);
}

/* ── Section shell ──────────────────────────────────────────────── */
.glam-hero {
  position: relative;
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  background: var(--h-bg);
  cursor: none;
}
@media (hover: none) { .glam-hero { cursor: auto; } }

/* ── Canvas sparkles ────────────────────────────────────────────── */
.glam-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

/* ── Film grain ─────────────────────────────────────────────────── */
.glam-grain {
  position: absolute;
  inset: -60%;
  width: 220%;
  height: 220%;
  pointer-events: none;
  z-index: 2;
  opacity: 0.038;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.88' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  background-size: 200px 200px;
  animation: glam-grain-shift 0.1s steps(1) infinite;
}
@media (prefers-reduced-motion: reduce) { .glam-grain { animation: none; } }

/* ── Radial bloom ───────────────────────────────────────────────── */
.glam-bloom {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 1;
  background:
    radial-gradient(ellipse 60% 65% at 50% 44%, var(--h-glow-bl) 0%, transparent 70%),
    radial-gradient(ellipse 40% 52% at 52% 40%, var(--h-glow-gd) 0%, transparent 68%);
  animation: glam-glow-pulse 7s ease-in-out infinite;
}
@media (prefers-reduced-motion: reduce) { .glam-bloom { animation: none; } }

/* ── Vignette ───────────────────────────────────────────────────── */
.glam-vignette {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 3;
  background: radial-gradient(ellipse 85% 85% at 50% 50%, transparent 38%, rgba(4, 6, 16, 0.78) 100%);
}

/* ── Custom cursor ──────────────────────────────────────────────── */
.glam-cursor {
  position: fixed;
  top: 0; left: 0;
  width: 32px; height: 32px;
  border-radius: 50%;
  border: 1.5px solid var(--h-gold);
  pointer-events: none;
  z-index: 9999;
  opacity: 0;
  will-change: transform;
  transition: border-color 0.25s;
  mix-blend-mode: screen;
}

/* ── Main composition wrapper ───────────────────────────────────── */
.glam-comp {
  position: relative;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  padding: 7rem 1rem 5rem;
}

/* ── Floating corner stats ──────────────────────────────────────── */
.glam-stat {
  position: absolute;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  opacity: 0;
  animation: glam-stat-in 0.8s ease forwards;
}
.glam-stat--tl { top: 7rem;  left:  max(1.5rem, 6vw); animation-delay: 1.2s; }
.glam-stat--tr { top: 7rem;  right: max(1.5rem, 6vw); text-align: right; animation-delay: 1.4s; }
.glam-stat--bl { bottom: 9rem; left:  max(1.5rem, 6vw); animation-delay: 1.6s; }
.glam-stat--br { bottom: 9rem; right: max(1.5rem, 6vw); text-align: right; animation-delay: 1.8s; }
@media (max-width: 640px) {
  .glam-stat--bl, .glam-stat--br { display: none; }
  .glam-stat--tl { top: 4.5rem; left: 1rem; }
  .glam-stat--tr { top: 4.5rem; right: 1rem; }
}
.stat-label {
  font-family: "Space Mono", monospace;
  font-size: 0.58rem;
  letter-spacing: 0.32em;
  text-transform: uppercase;
  color: var(--h-gold);
}
.stat-val {
  font-family: "Space Mono", monospace;
  font-size: 0.68rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--h-ink-dim);
}

/* ── Display name lines ─────────────────────────────────────────── */
.glam-name {
  font-family: "Cormorant Garamond", "Crimson Pro", serif;
  font-size: clamp(2.4rem, 9vw, 8rem);
  font-weight: 300;
  letter-spacing: clamp(0.12em, 1.6vw, 0.28em);
  text-transform: uppercase;
  color: var(--h-ink);
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  user-select: none;
  white-space: nowrap;
}
.glam-name--top { margin-bottom: clamp(-1.8rem, -4vw, -3.8rem); }
.glam-name--bot { margin-top:    clamp(-1.8rem, -4vw, -3.8rem); }

/* Each character — stagger blur/lift reveal */
.glam-char {
  display: inline-block;
  opacity: 0;
  animation: glam-letter-reveal 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
  will-change: transform, filter, opacity;
}

/* ── Portrait ───────────────────────────────────────────────────── */
.glam-portrait-wrap {
  position: relative;
  z-index: 20;
  width: clamp(170px, 26vw, 272px);
  flex-shrink: 0;
  opacity: 0;
  animation: glam-portrait-reveal 1.1s cubic-bezier(0.22, 1, 0.36, 1) 0.55s forwards;
}

@media (prefers-reduced-motion: no-preference) {
  .glam-portrait-wrap {
    animation:
      glam-portrait-reveal 1.1s cubic-bezier(0.22, 1, 0.36, 1) 0.55s forwards,
      glam-portrait-float  5.5s ease-in-out infinite 1.8s;
  }
}

.glam-portrait {
  position: relative;
  width: 100%;
  aspect-ratio: 2 / 3;
  border-radius: 62% 38% 53% 47% / 55% 63% 37% 45%;
  overflow: hidden;
  border: 1px solid rgba(194, 145, 58, 0.5);
  box-shadow:
    0 0 0 1px rgba(194, 145, 58, 0.10),
    0 0 45px 10px rgba(65, 105, 225, 0.22),
    0 0 90px 24px rgba(65, 105, 225, 0.08),
    inset 0 0 35px rgba(10, 14, 26, 0.45);
  will-change: transform;
  transition: box-shadow 0.5s ease;
}
.glam-portrait:hover {
  box-shadow:
    0 0 0 1px rgba(194, 145, 58, 0.28),
    0 0 65px 18px rgba(65, 105, 225, 0.34),
    0 0 110px 35px rgba(65, 105, 225, 0.14),
    inset 0 0 35px rgba(10, 14, 26, 0.35);
}

.glam-portrait-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  display: block;
}

/* Shine sweep overlay */
.glam-shine {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    108deg,
    transparent 25%,
    rgba(255, 255, 255, 0.13) 48%,
    rgba(255, 255, 255, 0.06) 52%,
    transparent 72%
  );
  transform: translateX(-110%);
  pointer-events: none;
  z-index: 5;
}
.glam-shine--active {
  animation: glam-shine-sweep 0.7s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

/* Atmospheric blue glow ring around portrait */
.glam-portrait-glow {
  position: absolute;
  inset: -20%;
  border-radius: inherit;
  pointer-events: none;
  z-index: -1;
  background: radial-gradient(ellipse at center, var(--h-glow-bl) 0%, transparent 68%);
  filter: blur(12px);
  animation: glam-glow-pulse 4.5s ease-in-out infinite 0.8s;
}
@media (prefers-reduced-motion: reduce) { .glam-portrait-glow { animation: none; } }

/* ── Tagline ────────────────────────────────────────────────────── */
.glam-tagline {
  margin-top: 2.25rem;
  font-family: "Crimson Pro", "Cormorant Garamond", serif;
  font-style: italic;
  font-size: clamp(0.9rem, 1.8vw, 1.2rem);
  font-weight: 300;
  letter-spacing: 0.07em;
  color: var(--h-ink-dim);
  text-align: center;
  max-width: 40ch;
  opacity: 0;
  animation: glam-fade-up 0.9s ease forwards;
  animation-delay: 1.05s;
}

/* ── CTA ────────────────────────────────────────────────────────── */
.glam-cta {
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: 0.65rem;
  margin-top: 1.8rem;
  padding: 0.75rem 2rem;
  font-family: "Space Mono", monospace;
  font-size: 0.68rem;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--h-gold);
  border: 1px solid rgba(194, 145, 58, 0.38);
  text-decoration: none;
  overflow: hidden;
  opacity: 0;
  animation: glam-fade-up 0.9s ease forwards;
  animation-delay: 1.2s;
  transition: color 0.32s, border-color 0.32s;
  will-change: translate;
}
.glam-cta::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--h-gold);
  transform: scaleX(0);
  transform-origin: left center;
  transition: transform 0.35s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 0;
}
.glam-cta:hover::before  { transform: scaleX(1); }
.glam-cta:hover          { color: var(--h-bg); border-color: var(--h-gold); }
.glam-cta-label,
.glam-cta-arrow { position: relative; z-index: 1; }
.glam-cta-arrow {
  width: 0.95rem;
  height: 0.95rem;
  transition: transform 0.22s ease;
  flex-shrink: 0;
}
.glam-cta:hover .glam-cta-arrow { transform: translateX(4px); }
.glam-cta:focus-visible {
  outline: 2px solid var(--h-gold);
  outline-offset: 4px;
}

/* ── Scroll cue ─────────────────────────────────────────────────── */
.glam-scroll {
  position: absolute;
  bottom: 1.25rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.45rem;
  z-index: 10;
  opacity: 0;
  animation: glam-fade-in 1s ease forwards;
  animation-delay: 1.75s;
}
.glam-scroll-label {
  font-family: "Space Mono", monospace;
  font-size: 0.52rem;
  letter-spacing: 0.44em;
  text-transform: uppercase;
  color: var(--h-ink-ghost);
}
.glam-scroll-line {
  display: block;
  width: 1px;
  height: 2.8rem;
  background: linear-gradient(to bottom, var(--h-gold), transparent);
  animation: glam-scroll-pulse 2.2s ease-in-out infinite;
  transform-origin: top center;
}
@media (prefers-reduced-motion: reduce) { .glam-scroll-line { animation: none; } }

/* ── Keyframes ───────────────────────────────────────────────────── */
@keyframes glam-letter-reveal {
  0%   { opacity: 0; filter: blur(16px); transform: translateY(-0.18em) skewX(8deg); }
  55%  { filter: blur(1px); }
  100% { opacity: 1; filter: blur(0);    transform: translateY(0) skewX(0deg); }
}

@keyframes glam-portrait-reveal {
  0%   { opacity: 0; transform: scale(0.87) translateY(14px); }
  100% { opacity: 1; transform: scale(1)    translateY(0); }
}

@keyframes glam-portrait-float {
  0%, 100% { transform: translateY(0px); }
  50%       { transform: translateY(-11px); }
}

@keyframes glam-glow-pulse {
  0%, 100% { opacity: 0.65; transform: scale(1); }
  50%       { opacity: 1;   transform: scale(1.1); }
}

@keyframes glam-shine-sweep {
  from { transform: translateX(-110%); }
  to   { transform: translateX(130%); }
}

@keyframes glam-grain-shift {
  0%   { transform: translate(0,    0); }
  10%  { transform: translate(-5%,  3%); }
  20%  { transform: translate( 4%, -6%); }
  30%  { transform: translate(-8%,  2%); }
  40%  { transform: translate( 2%,  8%); }
  50%  { transform: translate( 7%, -3%); }
  60%  { transform: translate(-3%,  5%); }
  70%  { transform: translate( 8%, -8%); }
  80%  { transform: translate(-6%,  4%); }
  90%  { transform: translate( 3%, -5%); }
  100% { transform: translate(-2%,  1%); }
}

@keyframes glam-fade-up {
  from { opacity: 0; transform: translateY(18px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes glam-fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}

@keyframes glam-stat-in {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes glam-scroll-pulse {
  0%, 100% { opacity: 0.35; transform: scaleY(1); }
  50%       { opacity: 1;   transform: scaleY(1.12); }
}
</style>
