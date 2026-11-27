<template>
  <main class="birthday-page" :class="{ 'motion-paused': !motionEnabled, 'is-celebrating': isCelebrating }" @pointermove="leaveSparkle" @pointerdown="scatterHearts">
    <div class="atmosphere" aria-hidden="true">
      <div class="aurora aurora-rose" /><div class="aurora aurora-gold" /><div class="aurora aurora-peach" />
      <span v-for="star in floatingStars" :key="star.id" class="floating-star" :style="star.style">{{ star.symbol }}</span>
      <span v-for="petal in petals" :key="petal.id" class="floating-petal" :style="petal.style" />
      <div class="balloon balloon-left"><span /></div>
      <div class="balloon balloon-right"><span /></div>
    </div>
    <div class="birthday-content">
      <header class="birthday-header">
        <span class="birthday-mark" aria-hidden="true">❋</span>
        <span>来自杨铁柱哥哥的特别生日祝福</span>
        <span class="header-note">把今天的快乐，送给你</span>
        <!-- <button class="motion-toggle" type="button" :aria-pressed="motionEnabled" :aria-label="motionEnabled ? '暂停页面动效' : '开启页面动效'" @click="toggleMotion"><span aria-hidden="true">{{ motionEnabled ? '✦' : '◌' }}</span> {{ motionEnabled ? '动效开' : '动效关' }}</button> -->
      </header>

      <section class="birthday-hero" aria-labelledby="birthday-title">
        <div class="hero-copy">
          <p class="eyebrow"><span aria-hidden="true">✦</span> 今天，你是主角</p>
          <h1 id="birthday-title">孃孃，<br><span>生日快乐</span><span class="title-star" aria-hidden="true">✳</span></h1>
          <p class="hero-description">把最暖的祝福，送给最亲爱的你。<br>愿你岁岁平安，日日欢喜，<br>往后的每一天，都有好心情。</p>
          <div class="birthday-signature"><span aria-hidden="true">♡</span> 愿所有美好，都围绕着你</div>
          <!-- <button class="fireworks-button" type="button" @click="celebrate"><span aria-hidden="true">✺</span> 为孃孃放烟花 <span aria-hidden="true">↗</span></button> -->
          <!-- <p class="interaction-hint">轻点空白处，也有小惊喜</p> -->
        </div>

        <div ref="cakeCard" class="cake-card" :class="{ 'has-wished': hasWished }" @pointermove="tiltCake" @pointerleave="resetCake">
          <div class="cake-halo" aria-hidden="true" />
          <div class="card-corner corner-top" aria-hidden="true">✧</div>
          <p class="cake-caption">生活有甜 · 岁岁有爱</p>
          <svg class="birthday-cake" viewBox="0 0 400 340" role="img" :aria-label="hasWished ? '已经吹灭蜡烛的生日蛋糕' : '点着蜡烛的生日蛋糕'">
            <defs>
              <linearGradient id="birthday-icing" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#fffaf0" />
                <stop offset="100%" stop-color="#f1dfbf" />
              </linearGradient>
              <radialGradient id="birthday-glow">
                <stop offset="0%" stop-color="#f5bd56" stop-opacity=".45" />
                <stop offset="100%" stop-color="#f5bd56" stop-opacity="0" />
              </radialGradient>
            </defs>
            <g class="cake-sparkles" fill="#b87d40">
              <path d="M68 120l3 10 10 3-10 3-3 10-3-10-10-3 10-3z" />
              <path d="M322 80l3 10 10 3-10 3-3 10-3-10-10-3 10-3z" />
              <path d="M332 198l2 7 7 2-7 2-2 7-2-7-7-2 7-2z" />
              <circle cx="94" cy="80" r="3" /><circle cx="303" cy="149" r="3" /><circle cx="65" cy="213" r="2" />
            </g>
            <ellipse cx="200" cy="296" rx="133" ry="18" fill="#b9866820" />
            <ellipse cx="200" cy="283" rx="139" ry="17" fill="#dbc7a7" />
            <ellipse cx="200" cy="279" rx="139" ry="16" fill="#fffaf0" stroke="#d6bc96" stroke-width="2" />
            <path d="M92 191v67c0 27 216 27 216 0v-67" fill="#e9b4a1" stroke="#c88a75" stroke-width="2" />
            <path d="M93 229c48 20 166 20 214 0v15c-48 20-166 20-214 0z" fill="#f7dbc4" />
            <path d="M92 189c0-27 216-27 216 0v21c0 15-19 18-24 5-5-11-13-10-16 3-4 18-24 18-28 0-3-12-15-12-18 3-4 18-26 18-29-1-2-13-15-16-19-3-6 17-25 13-27-2-2-12-15-12-19-2-6 14-25 9-25-6v-18z" fill="url(#birthday-icing)" stroke="#d6bc96" stroke-width="2" />
            <ellipse cx="200" cy="187" rx="108" ry="25" fill="#fff5e1" stroke="#d6bc96" stroke-width="2" />
            <g fill="#fffaf0" stroke="#e6d0ad" stroke-width="1.5">
              <path d="M112 189q-10-10 0-17 1-8 6-12 1 9 8 14 9 12-2 17z" />
              <path d="M270 189q-10-10 0-17 1-8 6-12 1 9 8 14 9 12-2 17z" />
              <path d="M145 201q-8-8 0-14 1-7 5-10 1 8 7 12 7 9-2 13z" />
              <path d="M240 201q-8-8 0-14 1-7 5-10 1 8 7 12 7 9-2 13z" />
            </g>
            <g fill="#bc463d" stroke="#a53b34" stroke-width="1.5">
              <path d="M139 172c-18-15-14-27-3-27 6 0 9 3 10 7 5-4 12-1 11 6-1 6-8 12-18 14z" />
              <path d="M252 171c-16-14-13-26-2-26 6 0 8 3 9 7 6-4 12 0 10 7-1 5-7 10-17 12z" />
            </g>
            <g fill="#617b4e"><path d="M134 147l-6-10 11 5 6-7 1 13z" /><path d="M247 147l-5-10 10 5 7-6-1 13z" /></g>
            <rect x="191" y="111" width="18" height="74" rx="4" fill="#c15347" />
            <g stroke="#f5d5ac" stroke-width="5"><path d="M192 125l16-9M192 146l16-9M192 167l16-9" /></g>
            <path d="M200 111v-10" stroke="#755239" stroke-width="3" stroke-linecap="round" />
            <g v-if="!hasWished" class="candle-flame">
              <circle cx="200" cy="84" r="45" fill="url(#birthday-glow)" />
              <path d="M200 59c2 13 14 21 12 32-2 17-25 17-25 0 0-12 11-20 13-32z" fill="#eeb45b" />
              <path d="M200 80c1 7 7 11 6 16-1 7-12 7-12 0 0-6 5-10 6-16z" fill="#fff2c7" />
            </g>
            <path v-else class="candle-smoke" d="M200 99c-14-12 14-16 0-30" fill="none" stroke="#baa58b" stroke-width="3" stroke-linecap="round" />
            <path d="M179 253q21 13 42 0" fill="none" stroke="#ac6153" stroke-width="2" stroke-linecap="round" />
            <g fill="#ac6153"><circle cx="174" cy="247" r="3" /><circle cx="226" cy="247" r="3" /></g>
          </svg>
          <button class="wish-button" type="button" :aria-pressed="hasWished" @click="toggleWish">
            <span aria-hidden="true">{{ hasWished ? '↺' : '✧' }}</span>
            {{ hasWished ? '再点亮蜡烛' : '许个愿，吹蜡烛' }}
          </button>
          <p class="wish-hint" role="status" aria-live="polite">{{ hasWished ? '心愿已悄悄收好，愿美好如约而至。' : '闭上眼睛，许一个小小的愿望吧。' }}</p>
          <div class="card-corner corner-bottom" aria-hidden="true">✧</div>
        </div>
      </section>

      <section class="birthday-wishes" aria-label="送给孃孃的三个祝福">
        <article v-for="wish in wishes" :key="wish.title" class="wish-item">
          <span class="wish-symbol" aria-hidden="true">{{ wish.symbol }}</span>
          <h2>{{ wish.title }}</h2>
          <p>{{ wish.description }}</p>
        </article>
      </section>

      <footer class="birthday-footer"><span aria-hidden="true">✦</span> 岁岁年年，爱与祝福常在 <span aria-hidden="true">✦</span></footer>
    </div>

    <div class="pointer-particles" aria-hidden="true">
      <span v-for="particle in pointerParticles" :key="particle.id" :class="['pointer-particle', { 'is-heart': particle.heart }]" :style="particle.style" @animationend="removeParticle(particle.id)">{{ particle.heart ? '♡' : '✦' }}</span>
    </div>
    <template v-if="isCelebrating">
      <div :key="`confetti-${celebrationCount}`" class="confetti" aria-hidden="true">
        <i v-for="piece in confetti" :key="piece.id" :style="piece.style" />
      </div>
      <div :key="`fireworks-${celebrationCount}`" class="fireworks" aria-hidden="true">
        <div v-for="burst in fireworkBursts" :key="burst.id" class="firework-burst" :style="burst.style">
          <span class="firework-flash" />
          <i v-for="spark in burst.sparks" :key="spark.id" :style="spark.style" />
        </div>
      </div>
      <div :key="`greeting-${celebrationCount}`" class="celebration-greeting" aria-hidden="true"><span>✦</span> 孃孃，生日快乐！<span>✦</span><small>愿每一个心愿，都开出花来</small></div>
    </template>
  </main>
</template>

<script setup lang="ts">
definePageMeta({ layout: false })
useSeoMeta({ title: '孃孃，生日快乐', description: '一份送给亲爱的孃孃的生日祝福：愿你岁岁平安，日日欢喜，健康自在，幸福常伴。' })
useHead({ titleTemplate: null })

const hasWished = ref(false)
const celebrationCount = ref(0)
const isCelebrating = ref(false)
const motionEnabled = ref(true)
const cakeCard = ref<HTMLElement | null>(null)
type PointerParticle = { id: number; heart: boolean; style: Record<string, string> }
const pointerParticles = ref<PointerParticle[]>([])
let particleId = 0
let lastSparkleTime = 0
let celebrationTimer: ReturnType<typeof setTimeout> | undefined
let motionPreference: MediaQueryList | undefined
const particleTimers = new Set<ReturnType<typeof setTimeout>>()
const wishes = [
  { symbol: '❀', title: '平安健康', description: '吃得香，睡得好，能上树，能下水。' },
  { symbol: '☀', title: '自在欢喜', description: '把日子过成喜欢的模样，常常笑，慢慢走。' },
  { symbol: '♡', title: '幸福常伴', description: '有人惦念，有人陪伴，每一天都暖暖的。' }
]
const confettiColors = ['#b94b41', '#d5aa62', '#78916b', '#e5a794', '#d985a3']
const floatingStars = Array.from({ length: 22 }, (_, id) => ({
  id,
  symbol: ['✦', '✧', '·', '✳'][id % 4],
  style: {
    left: `${(id * 37 + 3) % 100}%`, top: `${(id * 23 + 4) % 100}%`,
    fontSize: `${12 + (id % 4) * 6}px`,
    animationDelay: `${-id * 0.7}s`, animationDuration: `${5 + id % 5}s`
  }
}))
const petals = Array.from({ length: 9 }, (_, id) => ({
  id,
  style: {
    left: `${(id * 31 + 6) % 100}%`, animationDelay: `${-id * 2.1}s`,
    animationDuration: `${16 + id % 5}s`, '--sway': `${(id % 2 === 0 ? 1 : -1) * 100}px`
  }
}))
const confetti = Array.from({ length: 72 }, (_, id) => ({
  id,
  style: {
    left: `${(id * 29 + 7) % 100}%`,
    backgroundColor: confettiColors[id % confettiColors.length],
    animationDelay: `${0.3 + (id % 9) * 0.12}s`,
    animationDuration: `${2.8 + (id % 5) * 0.3}s`,
    '--drift': `${((id % 7) - 3) * 28}px`,
    '--turn': `${(id % 2 === 0 ? 1 : -1) * 540}deg`
  }
}))
const fireworkBursts = Array.from({ length: 6 }, (_, id) => ({
  id,
  style: {
    left: `${[18, 78, 48, 28, 85, 58][id]}%`, top: `${[28, 22, 40, 54, 52, 18][id]}%`,
    '--burst-delay': `${id * 0.48}s`, '--burst-color': confettiColors[id % confettiColors.length]
  },
  sparks: Array.from({ length: 20 }, (_, index) => {
    const angle = index / 20 * Math.PI * 2
    const radius = index % 2 === 0 ? 140 : 100
    return { id: index, style: { '--spark-x': `${Math.cos(angle) * radius}px`, '--spark-y': `${Math.sin(angle) * radius}px` } }
  })
}))

function celebrate() {
  if (celebrationTimer) clearTimeout(celebrationTimer)
  celebrationCount.value++
  isCelebrating.value = true
  celebrationTimer = setTimeout(() => { isCelebrating.value = false }, 5600)
}

function toggleWish() {
  hasWished.value = !hasWished.value
  if (hasWished.value) celebrate()
}

function removeParticle(id: number) {
  pointerParticles.value = pointerParticles.value.filter(particle => particle.id !== id)
}

function addParticle(x: number, y: number, heart: boolean, offset = 0) {
  const id = particleId++
  pointerParticles.value = [...pointerParticles.value.slice(-23), {
    id, heart,
    style: { left: `${x}px`, top: `${y}px`, '--particle-x': `${offset}px`, '--particle-turn': `${offset * 2}deg`, color: confettiColors[id % confettiColors.length] ?? '#b94b41' }
  }]
  const timer = setTimeout(() => { removeParticle(id); particleTimers.delete(timer) }, 1400)
  particleTimers.add(timer)
}

function leaveSparkle(event: PointerEvent) {
  if (!motionEnabled.value || event.pointerType !== 'mouse') return
  const now = performance.now()
  if (now - lastSparkleTime < 65) return
  lastSparkleTime = now
  addParticle(event.clientX, event.clientY, false)
}

function scatterHearts(event: PointerEvent) {
  if (!motionEnabled.value || !event.isPrimary || event.button !== 0) return
  for (let index = 0; index < 5; index++) addParticle(event.clientX, event.clientY, true, (index - 2) * 24)
}

function tiltCake(event: PointerEvent) {
  if (!motionEnabled.value || event.pointerType !== 'mouse' || !cakeCard.value) return
  const bounds = cakeCard.value.getBoundingClientRect()
  const x = (event.clientX - bounds.left) / bounds.width - 0.5
  const y = (event.clientY - bounds.top) / bounds.height - 0.5
  cakeCard.value.style.setProperty('--tilt-x', `${-y * 9}deg`)
  cakeCard.value.style.setProperty('--tilt-y', `${x * 9}deg`)
}

function resetCake() {
  cakeCard.value?.style.setProperty('--tilt-x', '0deg')
  cakeCard.value?.style.setProperty('--tilt-y', '0deg')
}

function toggleMotion() {
  motionEnabled.value = !motionEnabled.value
  if (!motionEnabled.value) {
    pointerParticles.value = []
    resetCake()
  }
}

function followMotionPreference(event: MediaQueryListEvent) {
  motionEnabled.value = !event.matches
  if (event.matches) { pointerParticles.value = []; resetCake() }
}

onMounted(() => {
  motionPreference = window.matchMedia('(prefers-reduced-motion: reduce)')
  motionEnabled.value = !motionPreference.matches
  motionPreference.addEventListener('change', followMotionPreference)
})

onBeforeUnmount(() => {
  if (celebrationTimer) clearTimeout(celebrationTimer)
  particleTimers.forEach(timer => clearTimeout(timer))
  motionPreference?.removeEventListener('change', followMotionPreference)
})
</script>

<style scoped>
.birthday-page {
  --birthday-red: #a63e35;
  --birthday-ink: #623e31;
  --birthday-muted: #866958;
  position: relative;
  isolation: isolate;
  overflow: hidden;
  color-scheme: light;
  min-height: 100svh;
  padding: 0 32px;
  color: var(--birthday-ink);
  background: radial-gradient(ellipse at 90% 20%, #eddbc14d, transparent 45%), #faf6ec;
  font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif;
}
.birthday-content { position: relative; z-index: 1; max-width: 1080px; margin: 0 auto; }
.birthday-header { display: flex; align-items: center; gap: 12px; min-height: 94px; border-bottom: 1px solid #b9956a45; font-size: 13px; letter-spacing: 2px; }
.birthday-mark { color: var(--birthday-red); font-size: 32px; line-height: 1; }
.header-note { margin-left: auto; color: var(--birthday-muted); font-size: 12px; letter-spacing: 1px; }
.birthday-hero { display: grid; grid-template-columns: 1.1fr 1fr; align-items: center; gap: 64px; padding: 70px 0 64px; }
.eyebrow { display: flex; align-items: center; gap: 10px; margin: 0 0 24px; color: var(--birthday-red); font-size: 13px; letter-spacing: 3px; }
.eyebrow span { font-size: 20px; }
h1, .wish-item h2 { font-family: 'Songti SC', 'STSong', 'SimSun', serif; font-weight: 600; }
h1 { margin: 0; font-size: clamp(36px, 4.4vw, 58px); line-height: 1.5; letter-spacing: 4px; }
h1 > span:first-of-type { color: var(--birthday-red); background: linear-gradient(110deg, #a63e35 15%, #c56d43 35%, #e4b96b 47%, #ae423d 60%, #a63e35 85%); background-size: 250% 100%; background-clip: text; -webkit-text-fill-color: transparent; animation: birthday-gilding 7s ease-in-out infinite; }
.title-star { display: inline-block; margin-left: 16px; color: #b68b4e; font-size: 32px; vertical-align: middle; }
.hero-description { margin: 26px 0; color: var(--birthday-muted); font-size: 16px; line-height: 2.1; letter-spacing: 1px; }
.birthday-signature { display: flex; align-items: center; gap: 9px; color: var(--birthday-red); font-size: 12px; letter-spacing: 1px; }
.birthday-signature span { font-size: 23px; }
.cake-card { position: relative; isolation: isolate; display: flex; flex-direction: column; align-items: center; min-width: 0; padding: 28px 22px 24px; border: 1px solid #d5b68d; border-radius: 180px 180px 12px 12px; background: linear-gradient(145deg, #fff8e9d9, #f2e8d8e8 60%, #eddbc7e8); box-shadow: 0 10px 0 -5px #faf6ec, 0 11px 0 -5px #d5b68d, 0 24px 65px -28px #a66c4959; transform: perspective(1000px) rotateX(var(--tilt-x, 0deg)) rotateY(var(--tilt-y, 0deg)); transition: transform .25s ease-out, box-shadow .4s; }
.cake-caption { margin: 16px 0 0; color: #8f6746; font-size: 12px; letter-spacing: 4px; }
.birthday-cake { display: block; width: 100%; max-width: 360px; height: auto; overflow: visible; animation: birthday-cake-float 5s ease-in-out infinite; }
.card-corner { position: absolute; color: #ac8050; font-size: 25px; }
.corner-top { top: 102px; left: 30px; }
.corner-bottom { bottom: 30px; right: 21px; }
.candle-flame { transform-origin: 200px 103px; animation: birthday-flicker 2s ease-in-out infinite alternate; }
.candle-smoke { animation: birthday-smoke 1.6s ease-out forwards; }
.wish-button { position: relative; overflow: hidden; display: inline-flex; align-items: center; justify-content: center; gap: 10px; min-height: 48px; padding: 12px 30px; border: 1px solid var(--birthday-red); border-radius: 6px; color: #fff8eb; background: var(--birthday-red); font-size: 15px; letter-spacing: 2px; box-shadow: 0 5px 22px #a63e3530; transition: background .2s, transform .2s; }
.wish-button:hover { background: #8d3029; transform: translateY(-2px); }
.wish-button:active { transform: translateY(0); }
.wish-button:focus-visible { outline: 3px solid #8d3029; outline-offset: 5px; }
.wish-button > span { font-size: 21px; line-height: 1; }
.wish-hint { min-height: 20px; margin: 15px 0 0; color: var(--birthday-muted); text-align: center; font-size: 12px; line-height: 1.8; }
.birthday-wishes { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); padding: 30px 0; border-top: 1px solid #b9956a45; border-bottom: 1px solid #b9956a45; }
.wish-item { position: relative; padding: 0 24px; text-align: center; transition: transform .35s; }
.wish-item + .wish-item { border-left: 1px solid #b9956a45; }
.wish-symbol { display: block; color: var(--birthday-red); font-size: 31px; line-height: 1.3; }
.wish-item h2 { margin: 12px 0 10px; font-size: 21px; letter-spacing: 3px; }
.wish-item p { margin: 0; color: var(--birthday-muted); font-size: 12px; line-height: 1.9; }
.birthday-footer { display: flex; align-items: center; justify-content: center; gap: 14px; padding: 31px 0; color: var(--birthday-muted); font-size: 11px; letter-spacing: 2px; }
.birthday-footer > span { color: #b58a51; }
.confetti { position: fixed; inset: 0; z-index: 100; overflow: hidden; pointer-events: none; }
.confetti i { position: absolute; top: -20px; width: 8px; height: 13px; opacity: 0; animation: birthday-confetti 3s ease-in forwards; }
.confetti i:nth-child(3n) { width: 9px; height: 9px; border-radius: 50%; }
.atmosphere { position: fixed; inset: 0; z-index: 0; overflow: hidden; pointer-events: none; }
.aurora { position: absolute; width: min(60vw, 750px); aspect-ratio: 1; border-radius: 50%; filter: blur(55px); opacity: .55; animation: birthday-aurora 18s ease-in-out infinite alternate; }
.aurora-rose { top: -35%; left: -16%; background: radial-gradient(circle, #ebc1bf99, transparent 68%); }
.aurora-gold { top: 5%; right: -20%; background: radial-gradient(circle, #eed3a6b3, transparent 68%); animation-delay: -6s; }
.aurora-peach { bottom: -45%; left: 20%; background: radial-gradient(circle, #efc7b399, transparent 68%); animation-delay: -12s; }
.floating-star { position: absolute; color: #b08a51; opacity: .25; animation: birthday-twinkle 6s ease-in-out infinite; }
.floating-petal { position: absolute; top: -30px; width: 11px; height: 17px; border-radius: 80% 0 80% 10%; background: linear-gradient(135deg, #edc3b5, #d99c9666); opacity: 0; animation: birthday-petal 18s linear infinite; }
.balloon { position: absolute; width: 72px; height: 88px; border-radius: 50% 50% 46% 46%; opacity: .5; animation: birthday-balloon 8s ease-in-out infinite; }
.balloon::before { content: ''; position: absolute; top: 12px; left: 16px; width: 12px; height: 25px; border-radius: 50%; background: #fff8; transform: rotate(27deg); }
.balloon::after { content: ''; position: absolute; bottom: -6px; left: calc(50% - 5px); border-left: 5px solid transparent; border-right: 5px solid transparent; border-bottom: 8px solid #c79780; }
.balloon > span { position: absolute; top: calc(100% + 6px); left: 50%; width: 30px; height: 145px; border-left: 1px solid #b48c6866; border-radius: 45%; transform: rotate(-9deg); }
.balloon-left { top: 43%; left: max(15px, calc(50% - 690px)); background: radial-gradient(circle at 28% 25%, #f8ddd0, #d69b89); transform: rotate(-12deg); }
.balloon-right { top: 65%; right: max(15px, calc(50% - 690px)); width: 58px; height: 73px; background: radial-gradient(circle at 28% 25%, #f9e6bd, #cdac69); animation-delay: -3s; }
.motion-toggle { display: inline-flex; align-items: center; justify-content: center; gap: 6px; min-height: 36px; padding: 6px 10px; border: 1px solid #b9956a55; border-radius: 30px; color: var(--birthday-muted); background: #fff9eea6; font-size: 11px; letter-spacing: 1px; white-space: nowrap; }
.motion-toggle > span { color: #b28b51; }
.motion-toggle:hover { border-color: #a63e3580; color: var(--birthday-red); }
.birthday-header { gap: 12px; }
.birthday-mark, .title-star { animation: birthday-spin 28s linear infinite; }
.hero-copy > * { animation: birthday-enter .9s both; }
.hero-copy > :nth-child(2) { animation-delay: .12s; }
.hero-copy > :nth-child(3) { animation-delay: .24s; }
.hero-copy > :nth-child(4) { animation-delay: .36s; }
.hero-copy > :nth-child(5), .hero-copy > :nth-child(6) { animation-delay: .48s; }
.fireworks-button { display: inline-flex; align-items: center; gap: 12px; margin-top: 28px; padding: 12px 19px; min-height: 46px; border: 1px solid #b9956a80; border-radius: 30px; color: var(--birthday-red); background: linear-gradient(120deg, #fffaf1, #f4e6d1); box-shadow: 0 5px 20px #b9956a16; font-size: 13px; letter-spacing: 1px; transition: box-shadow .3s, border-color .3s; }
.fireworks-button:hover { border-color: #aa7350; box-shadow: 0 5px 28px #b9956a40; }
.fireworks-button > span:first-child { display: inline-block; font-size: 20px; animation: birthday-spin 16s linear infinite; }
.interaction-hint { margin: 11px 0 0; color: var(--birthday-muted); font-size: 11px; letter-spacing: 1px; }
.cake-card::before { content: ''; position: absolute; inset: 9px; z-index: -1; border: 1px solid #cfa77b55; border-radius: 170px 170px 7px 7px; pointer-events: none; }
.cake-halo { position: absolute; top: 12%; left: 10%; z-index: -1; width: 80%; aspect-ratio: 1; border-radius: 50%; background: radial-gradient(circle, #ffe4a982, #f9deb633 45%, transparent 70%); animation: birthday-halo 5s ease-in-out infinite; pointer-events: none; }
.cake-card.has-wished { box-shadow: 0 10px 0 -5px #faf6ec, 0 11px 0 -5px #d5b68d, 0 15px 75px -20px #d7a25980; }
.cake-sparkles { transform-origin: 200px 170px; animation: birthday-cake-sparkles 4s ease-in-out infinite; }
.wish-button::after { content: ''; position: absolute; inset: -40% -80%; background: linear-gradient(110deg, transparent 35%, #fff5 48%, transparent 60%); transform: translateX(-75%); animation: birthday-button-shine 5s ease-in-out infinite; pointer-events: none; }
.wish-item:hover { transform: translateY(-6px); }
.wish-item::before { content: ''; position: absolute; inset: -12px 12px; z-index: -1; border-radius: 80px; background: radial-gradient(ellipse, #eed4ac50, transparent 70%); opacity: 0; transition: opacity .4s; }
.wish-item:hover::before { opacity: 1; }
.wish-item:hover .wish-symbol { animation: birthday-symbol .7s ease-in-out; }
.pointer-particles, .fireworks { position: fixed; inset: 0; z-index: 101; overflow: hidden; pointer-events: none; }
.pointer-particles { z-index: 90; }
.pointer-particle { position: absolute; margin: -9px 0 0 -9px; font-size: 18px; line-height: 1; opacity: 0; animation: birthday-trail 1.15s ease-out forwards; }
.pointer-particle.is-heart { font-size: 25px; font-weight: bold; }
.firework-burst { position: absolute; width: 0; height: 0; }
.firework-burst i { position: absolute; width: 5px; height: 5px; border-radius: 50%; color: var(--burst-color); background: currentColor; box-shadow: 0 0 8px currentColor, 0 0 18px currentColor; opacity: 0; animation: birthday-firework 1.6s cubic-bezier(.15,.5,.4,1) var(--burst-delay) both; }
.firework-burst i:nth-child(3n) { width: 3px; height: 3px; }
.firework-flash { position: absolute; inset: -30px; width: 60px; height: 60px; border: 1px solid var(--burst-color); border-radius: 50%; opacity: 0; animation: birthday-firework-ring 1s ease-out var(--burst-delay) both; }
.celebration-greeting { position: fixed; top: 12vh; left: 50%; z-index: 102; width: max-content; max-width: calc(100vw - 32px); padding: 20px 32px 17px; border: 1px solid #dfbd82; border-radius: 18px; color: var(--birthday-red); background: #fff8eaeF; box-shadow: 0 12px 70px #a57b4940, inset 0 0 30px #f8e4ba55; font-family: 'Songti SC', 'STSong', 'SimSun', serif; font-size: 27px; text-align: center; letter-spacing: 2px; pointer-events: none; transform: translateX(-50%); animation: birthday-greeting 5.6s both; }
.celebration-greeting > span { margin: 0 10px; color: #bd8d48; font-size: 20px; }
.celebration-greeting small { display: block; margin-top: 6px; color: #866958; font-family: 'PingFang SC', 'Microsoft YaHei', sans-serif; font-size: 11px; letter-spacing: 2px; }
@keyframes birthday-aurora { from { transform: translate3d(0, 0, 0) scale(1); } to { transform: translate3d(12%, 15%, 0) scale(1.15); } }
@keyframes birthday-twinkle { 0%, 100% { opacity: .15; transform: translateY(0) scale(.8); } 50% { opacity: .55; transform: translateY(-17px) scale(1.1) rotate(15deg); } }
@keyframes birthday-petal { 0% { opacity: 0; transform: translate3d(0, -30px, 0) rotate(0); } 12% { opacity: .45; } 85% { opacity: .45; } 100% { opacity: 0; transform: translate3d(var(--sway), 110vh, 0) rotate(330deg); } }
@keyframes birthday-balloon { 0%, 100% { transform: translateY(0) rotate(-8deg); } 50% { transform: translateY(-28px) rotate(6deg); } }
@keyframes birthday-spin { to { transform: rotate(360deg); } }
@keyframes birthday-enter { from { opacity: 0; transform: translateY(18px); } to { opacity: 1; transform: translateY(0); } }
@keyframes birthday-gilding { 0%, 100% { background-position: 100% 50%; } 50% { background-position: 0% 50%; } }
@keyframes birthday-halo { 0%, 100% { opacity: .55; transform: scale(.95); } 50% { opacity: 1; transform: scale(1.12); } }
@keyframes birthday-cake-float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-7px); } }
@keyframes birthday-cake-sparkles { 0%, 100% { opacity: .45; transform: scale(.96); } 50% { opacity: 1; transform: scale(1.04); } }
@keyframes birthday-button-shine { 0%, 60% { transform: translateX(-75%); } 90%, 100% { transform: translateX(75%); } }
@keyframes birthday-symbol { 0%, 100% { transform: scale(1); } 40% { transform: scale(1.25) rotate(-12deg); } 70% { transform: scale(1.12) rotate(8deg); } }
@keyframes birthday-trail { 0% { opacity: .9; transform: translate3d(0, 0, 0) scale(.5); } 25% { opacity: 1; } 100% { opacity: 0; transform: translate3d(var(--particle-x), -75px, 0) scale(1.3) rotate(var(--particle-turn)); } }
@keyframes birthday-firework { 0% { opacity: 0; transform: translate(0, 0) scale(.2); } 8% { opacity: 1; } 65% { opacity: .9; } 100% { opacity: 0; transform: translate(var(--spark-x), var(--spark-y)) scale(.2); } }
@keyframes birthday-firework-ring { 0% { opacity: .7; transform: scale(.1); } 100% { opacity: 0; transform: scale(3); } }
@keyframes birthday-greeting { 0% { opacity: 0; transform: translate(-50%, 18px) scale(.9); } 12%, 75% { opacity: 1; transform: translate(-50%, 0) scale(1); } 100% { opacity: 0; transform: translate(-50%, -15px) scale(1.02); } }
.motion-paused *, .motion-paused *::before, .motion-paused *::after { animation: none !important; transition: none !important; }
.motion-paused .atmosphere, .motion-paused .pointer-particles, .motion-paused .confetti, .motion-paused .fireworks { display: none; }
@keyframes birthday-flicker { from { transform: rotate(-4deg) scale(.96); } to { transform: rotate(4deg) scale(1.04); } }
@keyframes birthday-smoke { from { opacity: .7; transform: translateY(0); } to { opacity: 0; transform: translateY(-20px); } }
@keyframes birthday-confetti { 0% { opacity: 0; transform: translate3d(0, -20px, 0) rotate(0); } 10% { opacity: 1; } 85% { opacity: 1; } 100% { opacity: 0; transform: translate3d(var(--drift), 105vh, 0) rotate(var(--turn)); } }
@media (min-width: 1440px) { .birthday-hero { padding-top: 84px; padding-bottom: 84px; } }
@media (max-width: 800px) {
  .birthday-page { padding: 0 24px; }
  .birthday-hero { gap: 28px; padding: 48px 0; }
  h1 { font-size: 36px; letter-spacing: 2px; }
  .title-star { margin-left: 8px; font-size: 24px; }
  .hero-description { font-size: 14px; }
  .cake-card { padding: 22px 14px; }
  .cake-caption { font-size: 11px; letter-spacing: 2px; }
  .corner-top { left: 16px; }
  .corner-bottom { right: 12px; bottom: 54px; }
  .wish-button { padding: 11px 20px; font-size: 14px; }
  .wish-item { padding: 0 15px; }
}
@media (max-width: 600px) {
  .birthday-page { padding: 0 22px; }
  .birthday-header { min-height: 73px; font-size: 12px; letter-spacing: 1px; }
  .header-note { display: none; }
  .motion-toggle { margin-left: auto; font-size: 10px; padding: 6px 9px; }
  .balloon { opacity: .22; }
  .balloon-left { left: -33px; top: 29%; }
  .balloon-right { right: -22px; top: 60%; }
  .floating-star:nth-of-type(2n), .floating-petal:nth-of-type(2n) { display: none; }
  .firework-burst { transform: scale(.7); }
  .celebration-greeting { top: 10vh; padding: 17px 14px; font-size: 21px; letter-spacing: 1px; }
  .celebration-greeting > span { margin: 0 4px; font-size: 15px; }
  .fireworks-button { margin-top: 22px; }
  .birthday-hero { grid-template-columns: minmax(0, 1fr); gap: 33px; padding: 38px 0 42px; }
  .hero-copy { text-align: center; }
  .eyebrow, .birthday-signature { justify-content: center; }
  .eyebrow { margin-bottom: 14px; font-size: 12px; }
  h1 { font-size: clamp(32px, 8vw, 44px); line-height: 1.5; }
  .hero-description { margin: 18px 0 12px; font-size: 14px; }
  .cake-card { width: 100%; max-width: 360px; justify-self: center; padding: 24px 20px; }
  .birthday-cake { max-width: 300px; }
  .corner-top { left: 27px; }
  .corner-bottom { bottom: 29px; right: 18px; }
  .birthday-wishes { grid-template-columns: minmax(0, 1fr); padding: 0; }
  .wish-item { padding: 26px 12px; }
  .wish-item + .wish-item { border-left: 0; border-top: 1px dashed #b9956a45; }
  .wish-item h2 { margin-top: 7px; }
  .wish-item p { font-size: 13px; }
  .birthday-footer { gap: 10px; font-size: 10px; letter-spacing: 1px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation: none !important; transition: none !important; }
  .atmosphere, .candle-smoke, .confetti, .fireworks, .pointer-particles { display: none; }
  .cake-card { transform: none; }
  .wish-button:hover { transform: none; }
}
</style>
