<script setup>
// import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
  <!-- <span class="flex-center">
    <canvas id="springydemo"></canvas>
  </span> -->
  <div id="home-content" data-namespace="home">
    <!-- 2027 리뉴얼 히어로: 커서를 따라 움직이는 점 캔버스 -->
    <section id="hero" ref="hero">
      <canvas ref="canvas" aria-hidden="true"></canvas>
      <div class="hero-meta">EVERY.LITTLE.THING&reg;<br />GRAPHIC DESIGN LAB / SINCE 2012</div>
      <h2 class="hero-copy"><i>Small things,</i>strong<br />graphics<span class="red">.</span></h2>
      <div class="hero-meta hero-hint">MOVE YOUR CURSOR. MAKE A DIFFERENCE.</div>
    </section>
    <section id="back-text">
      <div>
        <div id="intro-desc">
          <div class="text-plane">
            Every.little.thing we does. And you know the things we does. graphic design lab. &gt;
            since 2012
          </div>
        </div>
      </div>
      <div class="orbitbox">
        <div class="orbit-meta">02 / GRAPHIC STUDY — IN ORBIT</div>
        <svg viewBox="0 0 420 320" aria-hidden="true">
          <g class="orbit" fill="none" stroke="currentColor" stroke-width="1.15">
            <ellipse cx="210" cy="160" rx="145" ry="45" />
            <ellipse cx="210" cy="160" rx="145" ry="45" transform="rotate(60 210 160)" />
            <ellipse cx="210" cy="160" rx="145" ry="45" transform="rotate(120 210 160)" />
            <circle cx="355" cy="160" r="8" fill="var(--point-color)" stroke="none" />
            <circle cx="137.5" cy="34.4" r="5" fill="currentColor" stroke="none" />
            <circle cx="137.5" cy="285.6" r="6" fill="currentColor" stroke="none" />
          </g>
          <circle cx="210" cy="160" r="19" fill="var(--point-color)" />
        </svg>
        <div class="orbit-meta orbit-end">LITTLE THINGS. BIG IDEAS.</div>
      </div>
      <div>
        <div id="nav-desc">
          <div class="nav-box">
            <RouterLink to="/about" class="text-plane text-plane-is-link">More About Us </RouterLink
            ><span>→</span>
          </div>
          <div class="nav-box">
            <RouterLink to="/project/list" class="text-plane text-plane-is-link"
              >Explore the project </RouterLink
            ><span>→</span>
          </div>
        </div>
      </div>
    </section>

    <section id="notice">
      <div id="notice-head">
        <RouterLink to="/notice/" class="out main-title-text text-plane text-plane-is-link"
          >Notice</RouterLink
        >
      </div>
      <div id="notice-desc">
        <RouterLink
          v-for="notice in notices"
          :to="`/notice/${notice._id}`"
          class="out main-title-text text-plane text-plane-is-link"
          :key="notice.id"
          >{{ notice.publishedDate }}<span>{{ notice.title }}</span></RouterLink
        >
      </div>
    </section>
  </div>
</template>

<script>
// 히어로 점 캔버스 (ELT_2027_renewal 시안의 인터랙션을 컴포넌트로 옮김)
function createDotField(hero, canvas) {
  const ctx = canvas.getContext('2d')
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches
  let w = 0, h = 0, ps = [], trail = [], m = { x: 0, y: 0 }, active = false, t = 0, rings = [], raf = 0
  const resize = () => {
    w = hero.clientWidth
    h = hero.clientHeight
    if (!w) return
    const d = Math.min(devicePixelRatio || 1, 2)
    canvas.width = w * d
    canvas.height = h * d
    ctx.setTransform(d, 0, 0, d, 0, 0)
    m = { x: w * 0.72, y: h * 0.5 }
    trail = Array.from({ length: 48 }, () => ({ ...m }))
    ps = Array.from({ length: 86 }, (_, i) => ({
      x: Math.random() * w, y: Math.random() * h, bx: Math.random() * w, by: Math.random() * h,
      vx: 0, vy: 0, r: 2 + Math.random() * 9, a: Math.random() * 6.28, d: 0.6 + Math.random() * 0.8,
      col: i % 10 === 0 ? '#f44d28' : i % 4 === 0 ? '#b6b4ac' : '#d4d2ca'
    }))
    if (reduce) paint()
  }
  const track = (e) => {
    const b = hero.getBoundingClientRect()
    m = { x: e.clientX - b.left, y: e.clientY - b.top }
    active = true
  }
  const onLeave = () => (active = false)
  const onUp = (e) => { if (e.pointerType === 'touch') active = false }
  const onDown = (e) => {
    track(e)
    rings.push({ x: m.x, y: m.y, r: 0, a: 0.6 })
    ps.forEach((p) => {
      const x = p.x - m.x, y = p.y - m.y, d = Math.hypot(x, y) || 1
      if (d < 200) { p.vx += (x / d) * 13; p.vy += (y / d) * 13 }
    })
  }
  function paint() {
    if (!w) return
    t++
    ctx.clearRect(0, 0, w, h)
    if (!active) {
      m.x = w * 0.72 + Math.cos(t * 0.004) * w * 0.13
      m.y = h * 0.5 + Math.sin(t * 0.006) * h * 0.18
    }
    trail.forEach((q, i) => {
      const a = i ? trail[i - 1] : m
      q.x += (a.x - q.x) * (i ? 0.22 : 0.12)
      q.y += (a.y - q.y) * (i ? 0.22 : 0.12)
    })
    ps.forEach((p, i) => {
      const q = trail[i % 48], a = p.a + t * 0.007 * p.d, rad = 30 + i * 2.1
      const tx = i < 48 ? q.x + Math.cos(a) * rad : p.bx + Math.sin(a) * 25
      const ty = i < 48 ? q.y + Math.sin(a) * rad * 0.7 : p.by + Math.cos(a) * 25
      p.vx = (p.vx + (tx - p.x) * 0.004 * p.d) * 0.94
      p.vy = (p.vy + (ty - p.y) * 0.004 * p.d) * 0.94
      if (!reduce) { p.x += p.vx; p.y += p.vy }
      ctx.fillStyle = p.col
      ctx.beginPath()
      ctx.arc(p.x, p.y, p.r, 0, 7)
      ctx.fill()
    })
    rings = rings.filter((q) => q.a > 0.02)
    rings.forEach((q) => {
      q.r += 3
      q.a *= 0.96
      ctx.strokeStyle = `rgba(244,77,40,${q.a})`
      ctx.beginPath()
      ctx.arc(q.x, q.y, q.r, 0, 7)
      ctx.stroke()
    })
  }
  const loop = () => { paint(); raf = requestAnimationFrame(loop) }
  hero.addEventListener('pointermove', track)
  hero.addEventListener('pointerleave', onLeave)
  hero.addEventListener('pointerup', onUp)
  hero.addEventListener('pointerdown', onDown)
  const ro = new ResizeObserver(resize)
  ro.observe(hero)
  resize()
  if (!reduce) loop()
  return () => {
    cancelAnimationFrame(raf)
    ro.disconnect()
    hero.removeEventListener('pointermove', track)
    hero.removeEventListener('pointerleave', onLeave)
    hero.removeEventListener('pointerup', onUp)
    hero.removeEventListener('pointerdown', onDown)
  }
}

const effect = () => {
  // 링크 hover 시 커서 라인 강조 (기존 동작 유지)
  $('a, button, #intro-desc, #notice-desc').hover(
    function () {
      $('line').addClass('line-animate')
    },
    function () {
      $('line').removeClass('line-animate')
    }
  )
}

export default {
  name: 'HomeView',
  data: () => ({
    notices: []
  }),
  inject: ['$axios'],
  methods: {
    async fetchArticleList(query) {
      const qs = (obj) => {
        const str = []
        for (const p in obj) {
          if (obj.hasOwnProperty(p)) {
            str.push(encodeURIComponent(p) + '=' + encodeURIComponent(JSON.stringify(obj[p])))
          }
        }
        return str.join('&')
      }
      const qq = qs(query)

      return this.$axios.get('/contents?' + qq).then(({ data }) => data)
    },
    async reload() {
      this.fetchArticleList({
        filter: { category: 'notice' },
        sort: { publishedDate: -1 },
        limit: 2
      }).then((l) => {
        this.notices = l
      })
    }
  },
  mounted() {
    this.reload()
    effect()
    this.stopDots = createDotField(this.$refs.hero, this.$refs.canvas)
  },
  beforeUnmount() {
    this.stopDots?.()
  }
}
</script>

<style scoped>
/* 고정 헤더(#header)와 겹치지 않도록 헤더 높이만큼 띄움.
   margin은 상위 요소로 상쇄(collapse)되어 헤더까지 밀리므로 padding 사용 */
#home-content {
  padding-top: 5rem;
}
#hero {
  position: relative;
  overflow: hidden;
  height: clamp(420px, 57vw, 700px);

  margin-bottom: 1rem;
  cursor: crosshair;
}
#hero canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  touch-action: pan-y;
}
.hero-meta {
  position: absolute;
  left: 9%;
  top: 24px;
  pointer-events: none;
  font-size: 11px;
  letter-spacing: 0.08em;
  font-weight: 700;
  line-height: 1.5;
}
.hero-hint {
  top: auto;
  bottom: 24px;
}
.hero-copy {
  position: absolute;
  left: 9%;
  top: 50%;
  transform: translateY(-50%);
  margin: 0;
  pointer-events: none;
  font-family: Helvetica, Arial, sans-serif;
  font-weight: 900;
  font-size: clamp(55px, 10.4vw, 150px);
  line-height: 0.85;
  letter-spacing: -0.075em;
}
.hero-copy i {
  display: block;
  font-family: Didot, Georgia, serif;
  font-weight: 400;
  font-size: 0.71em;
  letter-spacing: -0.07em;
}
.red {
  color: var(--point-color);
}
.orbitbox {
  position: relative;
  height: 340px;
  display: grid;
  place-items: center;
  border-top: 1px solid #999;
  border-bottom: 1px solid #999;
  margin: 45px 0 55px;
  overflow: hidden;
  color: var(--main-text-color);
}
.orbitbox svg {
  height: 92%;
  max-width: 90%;
}
.orbit {
  transform-origin: center;
  animation: spin 24s linear infinite;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.orbit-meta {
  position: absolute;
  left: 0;
  top: 16px;
  font-size: 11px;
  letter-spacing: 0.08em;
  font-weight: 700;
}
#nav-desc {
  margin-top: 0;
}
.orbit-end {
  left: auto;
  right: 0;
  top: auto;
  bottom: 16px;
}
@media (max-width: 760px) {
  .hero-meta,
  .hero-copy {
    left: 6%;
  }
  .orbitbox {
    height: 230px;
  }
}
@media (prefers-reduced-motion: reduce) {
  .orbit {
    animation: none;
  }
}
</style>
