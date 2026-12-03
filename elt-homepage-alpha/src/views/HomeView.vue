<script setup>
// import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
  <!-- <span class="flex-center">
    <canvas id="springydemo"></canvas>
  </span> -->
  <div id="home-content" data-namespace="home">
    <!-- V18: 한 열 화면에서는 커버 아래 소개글, 2열(DUO) 화면에서는 커버 | 소개글 -->
    <div class="elt-opening">
      <!-- 2027 커버: 커서를 따라 움직이는 점 캔버스. V12: 상단 워드마크 자리에 두 줄 슬로건 -->
      <section id="hero" ref="hero">
        <canvas ref="canvas" aria-hidden="true"></canvas>
        <div class="hero-meta hero-brand">
          <span class="elt-cover-slogan">every.little.thing<br />is gona be Alright.</span>
        </div>
        <h2 class="hero-copy" ref="copy">
          <i>Small things,</i><span class="strong-type" ref="strong">Strong<br />Graphics<span class="red">.</span></span>
        </h2>
        <div class="hero-meta hero-hint">MOVE YOUR CURSOR. MAKE A DIFFERENCE.</div>
      </section>
      <div class="elt-intro-side" ref="introSide">
        <div id="intro-desc">
          <div class="text-plane" ref="intro">
            Every.little.thing we does. And you know the things we does. graphic design lab. &gt;
            since 2012
          </div>
        </div>
      </div>
    </div>
    <section id="back-text">
      <div class="elt-feature-grid">
      <div class="orbitbox">
        <div class="orbit-meta">02 / GRAPHIC STUDY — IN ORBIT</div>
        <!-- 타원 3개·위성 3개가 각각 독립적으로 움직임 (createOrbit), 중앙 E 심볼은 흰색 고정 -->
        <svg class="elt-orbit" ref="orbit" viewBox="0 0 420 320" role="img" aria-label="Orbital graphic">
          <g>
            <ellipse class="orbit-track" cx="210" cy="160" rx="105" ry="35" />
            <ellipse class="orbit-track" cx="210" cy="160" rx="126" ry="45" transform="rotate(60 210 160)" />
            <ellipse class="orbit-track" cx="210" cy="160" rx="145" ry="53" transform="rotate(120 210 160)" />
          </g>
          <g class="orbit-moons">
            <circle cx="310" cy="160" r="4.5" />
            <circle cx="145" cy="50" r="7.5" />
            <circle cx="100" cy="230" r="12" />
          </g>
          <defs>
            <clipPath id="eltMoonClip0" clipPathUnits="userSpaceOnUse"><circle r="4.5" /></clipPath>
            <clipPath id="eltMoonClip1" clipPathUnits="userSpaceOnUse"><circle r="7.5" /></clipPath>
          </defs>
          <!-- 위성끼리 겹치는 면적은 흰색 -->
          <g class="orbit-overlap" pointer-events="none">
            <g clip-path="url(#eltMoonClip0)"><circle data-moon="1" r="7.5" /></g>
            <g clip-path="url(#eltMoonClip0)"><circle data-moon="2" r="12" /></g>
            <g clip-path="url(#eltMoonClip1)"><circle data-moon="2" r="12" /></g>
          </g>
          <circle class="orbit-logo-back" cx="210" cy="160" r="35" />
          <svg class="orbit-logo" x="180" y="130" width="60" height="60" viewBox="0 0 21.62 21.7" aria-hidden="true">
            <path d="M12.69,14.19c.22,0,.41.09.59.26.17.18.26.39.26.64s-.08.46-.26.63c-.17.17-.37.25-.59.25h-2.27c-.63,0-1.19-.1-1.7-.3-.51-.2-.95-.48-1.33-.84-.38-.36-.68-.78-.89-1.28-.21-.5-.31-.93-.31-1.52,0-.25.08-.46.25-.64.17-.18.39-.26.68-.26s.52.09.69.26c.17.17.26.38.26.64,0,.33.05.54.15.81.1.27.26.51.47.71.21.2.47.36.77.46.3.11.62.16.96.16h2.27ZM8.89,10.74c0-.25.07-.47.22-.64.15-.17.35-.26.6-.26h3.39v-.21c0-.35-.06-.68-.18-1-.12-.31-.3-.59-.53-.82-.24-.23-.51-.42-.82-.55-.31-.14-.64-.2-1-.2s-.68.06-.99.19c-.31.13-.58.31-.82.53-.24.22-.41.48-.54.78-.12.3-.16.5-.16.84,0,.26-.08.47-.26.64-.17.17-.4.26-.7.26-.27,0-.49-.08-.67-.25-.17-.16-.26-.38-.26-.65,0-.59.1-1.02.34-1.54.24-.51.56-.96.95-1.35.39-.38.85-.69,1.37-.91.52-.22,1.1-.33,1.72-.33s1.2.11,1.73.35c.53.23.99.55,1.38.94.39.4.71.86.94,1.38.23.52.35,1.08.35,1.68v1.11c0,.12-.02.24-.07.35-.05.11-.11.2-.19.28-.08.08-.18.14-.29.18-.11.04-.22.07-.35.07h-4.37c-.25,0-.45-.08-.6-.25-.15-.17-.22-.38-.22-.63" />
            <path d="M3.67,17.49c-.21,0-.42-.09-.56-.26-1.46-1.77-2.27-4.02-2.27-6.32C.84,5.43,5.29.97,10.77.97c1.83,0,3.61.5,5.16,1.45.34.21.45.66.24,1-.21.34-.66.45-1,.24-1.32-.81-2.85-1.23-4.41-1.23C6.1,2.43,2.29,6.23,2.29,10.91c0,1.97.69,3.88,1.94,5.39.26.31.21.77-.1,1.03-.14.11-.3.17-.46.17Z" />
            <path d="M10.77,20.84c-2.06,0-4.04-.63-5.72-1.81-.33-.23-.41-.69-.18-1.01.23-.33.69-.41,1.01-.18,1.43,1.01,3.12,1.54,4.88,1.54,4.68,0,8.48-3.8,8.48-8.48,0-2.15-.8-4.2-2.27-5.77-.27-.29-.26-.76.04-1.03.29-.27.76-.26,1.03.04,1.71,1.84,2.65,4.24,2.65,6.76,0,5.48-4.46,9.94-9.94,9.94Z" />
          </svg>
        </svg>
        <div class="orbit-meta orbit-end">LITTLE THINGS. BIG IDEAS.</div>
      </div>
      <!-- V14: 최신 프로젝트 1건 (Gallery와 같은 목록의 첫 항목) -->
      <section class="elt-latest" aria-label="Latest project">
        <div class="elt-latest-heading">03 / LATEST PROJECT</div>
        <RouterLink class="elt-latest-link" :to="latest ? '/project/' + latest._id : '/project/gallery'">
          <div class="elt-latest-media" v-if="latest?.mainImg">
            <img :src="`https://resize.samworks.io/crop/1200/webp/${latest.mainImg}`" :alt="latest.title" />
          </div>
          <div class="elt-latest-caption">
            <span class="elt-latest-title">{{ latest?.title || 'Latest project' }}</span><span aria-hidden="true">↗</span>
          </div>
        </RouterLink>
      </section>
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
// ── 2027 V2 홈 모션 (ELT_2027_Developer 패키지의 orbit.js·type-shuffle.js·점 캔버스를 컴포넌트용으로 옮김)
const reducedMotion = () => matchMedia('(prefers-reduced-motion: reduce)')
const cssVar = (name) => getComputedStyle(document.documentElement).getPropertyValue(name).trim()

// 히어로 점 캔버스: 색은 CSS 변수(포인트 컬러, --dot-a, --dot-b)를 읽어 라이트/다크 전환을 따름
function createDotField(hero, canvas) {
  const ctx = canvas.getContext('2d')
  const reduce = reducedMotion().matches
  let w = 0, h = 0, ps = [], trail = [], m = { x: 0, y: 0 }, active = false, t = 0, rings = [], raf = 0
  let palette = []
  const syncPalette = () => {
    palette = ['--point-color', '--dot-a', '--dot-b'].map(cssVar)
  }
  syncPalette()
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
    ps = Array.from({ length: 86 }, () => ({
      x: Math.random() * w, y: Math.random() * h, bx: Math.random() * w, by: Math.random() * h,
      vx: 0, vy: 0, r: 2 + Math.random() * 9, a: Math.random() * 6.28, d: 0.6 + Math.random() * 0.8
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
      ctx.fillStyle = palette[i % 10 === 0 ? 0 : i % 4 === 0 ? 1 : 2]
      ctx.beginPath()
      ctx.arc(p.x, p.y, p.r, 0, 7)
      ctx.fill()
    })
    rings = rings.filter((q) => q.a > 0.02)
    rings.forEach((q) => {
      q.r += 3
      q.a *= 0.96
      ctx.strokeStyle = palette[0]
      ctx.globalAlpha = q.a
      ctx.beginPath()
      ctx.arc(q.x, q.y, q.r, 0, 7)
      ctx.stroke()
      ctx.globalAlpha = 1
    })
  }
  const darkQuery = matchMedia('(prefers-color-scheme: dark)')
  const onTheme = () => { syncPalette(); if (reduce) paint() }
  // Safari 13 이하는 addEventListener 미지원 → addListener 사용
  if (darkQuery.addEventListener) darkQuery.addEventListener('change', onTheme)
  else darkQuery.addListener(onTheme)
  const loop = () => { paint(); raf = requestAnimationFrame(loop) }
  hero.addEventListener('pointermove', track)
  hero.addEventListener('pointerleave', onLeave)
  hero.addEventListener('pointercancel', onLeave)
  hero.addEventListener('pointerup', onUp)
  hero.addEventListener('pointerdown', onDown)
  const ro = new ResizeObserver(resize)
  ro.observe(hero)
  resize()
  if (!reduce) loop()
  return () => {
    cancelAnimationFrame(raf)
    ro.disconnect()
    if (darkQuery.removeEventListener) darkQuery.removeEventListener('change', onTheme)
    else darkQuery.removeListener(onTheme)
    hero.removeEventListener('pointermove', track)
    hero.removeEventListener('pointerleave', onLeave)
    hero.removeEventListener('pointercancel', onLeave)
    hero.removeEventListener('pointerup', onUp)
    hero.removeEventListener('pointerdown', onDown)
  }
}

// V9 커버 모션: "Strong" "Graphics" 글자 사이 무작위 위치 3곳(한 단어에 2곳)에 틈을 열고
// 포인트 컬러 도형 1개 + Gallery 대표 이미지 2장을 무작위 순서로 보여 줌. 약 2.2초, 홈이 보이는 동안 10초마다 반복.
// 서체는 index.html이 새로고침마다 고른 html[data-face]를 그대로 사용
const APERTURE_SHAPES = [
  '<circle cx="50" cy="40" r="32" fill="currentColor"/><circle cx="50" cy="40" r="13" fill="var(--bg-color,#eeede7)"/>',
  '<g fill="none" stroke="currentColor" stroke-width="6"><ellipse cx="50" cy="40" rx="39" ry="13"/><ellipse cx="50" cy="40" rx="39" ry="13" transform="rotate(60 50 40)"/><ellipse cx="50" cy="40" rx="39" ry="13" transform="rotate(120 50 40)"/></g>',
  '<path fill="currentColor" d="M50 0L59 28L90 10L72 35L100 40L72 48L90 70L59 54L50 80L41 54L10 70L28 48L0 40L28 35L10 10L41 28Z"/>'
]
function createAperture(el, loadImages) {
  if (!el) return () => {}
  const reduced = reducedMotion()
  let raf = 0, stopped = false, playing = false, intervalId = 0
  let original = el.innerHTML
  // V18 펼침 전환 중에는 모션을 쉼
  const unfolding = () => document.documentElement.dataset.eltUnfold === '1'
  const shuffle = (a) => {
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1))
      ;[a[i], a[j]] = [a[j], a[i]]
    }
    return a
  }
  const visible = () =>
    !stopped && el.isConnected && el.getClientRects().length > 0 && !document.hidden && !unfolding()
  // 이미지 목록은 한 번만 불러와 재사용
  let images = null
  const getImages = async () => {
    if (!images) images = await loadImages().catch(() => [])
    return images
  }
  const words = ['Strong', 'Graphics']
  const pickPositions = () => {
    const double = Math.floor(Math.random() * 2)
    return words.map((w, i) =>
      shuffle(Array.from({ length: w.length - 1 }, (_, j) => j + 1))
        .slice(0, i === double ? 2 : 1)
        .sort((a, b) => a - b)
    )
  }
  const play = async () => {
    if (playing || !visible() || reduced.matches) return
    playing = true
    const urls = await getImages()
    const picks = shuffle([...new Set(urls.filter(Boolean))]).slice(0, 2)
    // 직전과 같은 틈 위치 조합은 피함
    let positions = pickPositions()
    try {
      const prev = sessionStorage.getItem('elt-aperture-positions')
      while (JSON.stringify(positions) === prev) positions = pickPositions()
      sessionStorage.setItem('elt-aperture-positions', JSON.stringify(positions))
    } catch (e) {}
    const contents = shuffle([{ shape: true }, ...picks.map((src) => ({ src }))])
    const slots = [], lines = []
    let cursor = 0
    const gap = (item) => {
      const box = document.createElement('span')
      box.className = 'elt-aperture-window'
      box.setAttribute('aria-hidden', 'true')
      let img = null
      if (item.shape) {
        box.innerHTML =
          '<svg viewBox="0 0 100 80" aria-hidden="true">' +
          APERTURE_SHAPES[Math.floor(Math.random() * APERTURE_SHAPES.length)] +
          '</svg>'
      } else {
        img = new Image()
        img.alt = ''
        img.src = item.src
        box.append(img)
      }
      slots.push({ box, img })
      return box
    }
    const nodes = words.map((w, i) => {
      const l = document.createElement('span')
      l.className = 'elt-aperture-line'
      const pair = document.createElement('span')
      pair.className = 'elt-aperture-pair'
      let from = 0
      for (const pos of positions[i]) {
        pair.append(w.slice(from, pos))
        if (contents[cursor]) pair.append(gap(contents[cursor++]))
        from = pos
      }
      pair.append(w.slice(from))
      if (i === 1) {
        const dot = document.createElement('span')
        dot.className = 'red'
        dot.textContent = '.'
        pair.append(dot)
      }
      l.append(pair)
      lines.push({ l, pair })
      return l
    })
    // 이미지 디코딩은 최대 0.45초만 기다림
    await Promise.all(
      slots
        .filter((s) => s.img)
        .map(({ img }) => Promise.race([img.decode().catch(() => {}), new Promise((r) => setTimeout(r, 450))]))
    )
    if (reduced.matches || !visible()) {
      playing = false
      return
    }
    original = el.innerHTML
    el.replaceChildren(...nodes)
    const ease = (x) => x * x * (3 - 2 * x)
    const t0 = performance.now()
    const frame = (now) => {
      const t = now - t0
      if (stopped) return
      if (reduced.matches || t >= 2200 || !visible()) {
        el.innerHTML = original
        playing = false
        return
      }
      const em = parseFloat(getComputedStyle(el).fontSize)
      // 틈마다 65ms씩 늦게 열림
      slots.forEach((s, i) => {
        const p = Math.max(0, Math.min(1, (t - 60 - i * 65) / 1900))
        const open = p < 0.23 ? ease(p / 0.23) : p < 0.73 ? 1 : 1 - ease((p - 0.73) / 0.27)
        s.box.style.width = open * em * 0.8 + 'px'
      })
      // 틈이 열려도 줄이 칼럼을 넘지 않도록 가로로만 축소
      for (const { l, pair } of lines) {
        pair.style.transform = 'none'
        const width = pair.getBoundingClientRect().width
        pair.style.transform = 'scaleX(' + Math.min(1, l.clientWidth / Math.max(1, width)) + ')'
      }
      raf = requestAnimationFrame(frame)
    }
    raf = requestAnimationFrame(frame)
  }
  const onVisibility = () => {
    if (!document.hidden) play()
  }
  const fontsReady = document.fonts
    ? Promise.race([document.fonts.ready, new Promise((r) => setTimeout(r, 600))])
    : Promise.resolve()
  fontsReady.then(() => {
    if (stopped) return
    play()
    intervalId = setInterval(play, 10000)
    document.addEventListener('visibilitychange', onVisibility)
  })
  return () => {
    stopped = true
    clearInterval(intervalId)
    cancelAnimationFrame(raf)
    document.removeEventListener('visibilitychange', onVisibility)
    if (playing) el.innerHTML = original
  }
}

// V14~V18 2열(DUO) 홈 배치. 아래 조건이면 html[data-elt-duo="1"]로 커버 | 소개글, 궤도 | 최신 프로젝트 등을 2열로 배치
// - 폴더블이 화면을 좌우 두 영역(viewport segments)으로 알려 줄 때
// - 창 폭 1920px 이상
// - 창 폭 600~1200px이고 가로/세로 비율 0.72~1.65 (펼친 폴더블·태블릿·정사각형에 가까운 창)
function viewportSegments() {
  try {
    return Array.from(
      window.viewport?.segments || window.visualViewport?.segments || window.getWindowSegments?.() || []
    ).sort((a, b) => (a.left ?? a.x ?? 0) - (b.left ?? b.x ?? 0))
  } catch (e) {
    return []
  }
}
function isDuoViewport() {
  try {
    if (matchMedia('(horizontal-viewport-segments: 2)').matches) return true
    const seg = viewportSegments()
    if (seg.some((s, i) => i && Math.abs((s.left ?? s.x ?? 0) - (seg[0].left ?? seg[0].x ?? 0)) > 100)) return true
  } catch (e) {}
  const w = innerWidth, ratio = w / Math.max(1, innerHeight)
  return w >= 1920 || (w >= 600 && w <= 1200 && ratio >= 0.72 && ratio <= 1.65)
}

function createDuoLayout({ hero, copy, strong, intro, introSide }) {
  if (!hero || !copy || !strong || !intro || !introSide) return () => {}
  const root = document.documentElement
  const small = copy.querySelector('i')
  const reduced = reducedMotion()
  let frame = 0, alignFrame = 0, saved = null, active = []

  // 2열: 커버 칸 폭에 맞춰 문구 크기를 정하고, 넘치면 최대 4번 줄임 (개방 모션 중에는 건너뜀)
  const fitDuo = () => {
    copy.style.removeProperty('--elt-duo-font')
    if (!hero.clientWidth) return
    let f = Math.min(innerWidth >= 1920 ? 240 : 150, hero.clientWidth * 0.235)
    copy.style.setProperty('--elt-duo-font', f + 'px')
    if (copy.querySelector('.elt-aperture-window')) return
    for (let i = 0; i < 4; i++) {
      const w = Math.max(strong.scrollWidth, small.scrollWidth)
      if (w <= copy.clientWidth) break
      f *= (copy.clientWidth / w) * 0.98
      copy.style.setProperty('--elt-duo-font', f + 'px')
    }
  }

  // V18 모바일(760px 이하 한 열): 13.9vw를 기본으로 하되 가장 긴 단어가 칼럼 폭을 넘으면 줄임
  const ctx = document.createElement('canvas').getContext('2d')
  const fitMobile = () => {
    copy.style.removeProperty('--elt-mobile-fit')
    if (root.dataset.eltDuo !== '0' || innerWidth > 760) return
    let f = parseFloat(getComputedStyle(copy).fontSize)
    for (let j = 0; j < 4; j++) {
      let max = 0
      for (const [n, words] of [[small, ['Small things,']], [strong, ['Strong', 'Graphics.']]]) {
        const c = getComputedStyle(n)
        ctx.font = `${c.fontStyle} ${c.fontWeight} ${c.fontSize} ${c.fontFamily}`
        const ls = parseFloat(c.letterSpacing) || 0
        for (const w of words) max = Math.max(max, ctx.measureText(w).width + Math.max(0, w.length - 1) * ls)
      }
      if (max <= copy.clientWidth * 0.98) break
      f *= (copy.clientWidth * 0.97) / max
      copy.style.setProperty('--elt-mobile-fit', f + 'px')
    }
  }

  // V17: 2열에서 오른쪽 소개글의 아래쪽 끝을 "Graphics." 아래쪽 끝에 맞춤
  const alignIntro = () => {
    if (root.dataset.eltDuo !== '1') {
      introSide.style.removeProperty('--elt-intro-bottom')
      return
    }
    const a = hero.getBoundingClientRect(), b = copy.getBoundingClientRect()
    if (!a.height || !b.height) return
    introSide.style.setProperty('--elt-intro-bottom', Math.max(0, a.bottom - b.bottom) + 'px')
  }
  const queueAlign = () => {
    cancelAnimationFrame(alignFrame)
    alignFrame = requestAnimationFrame(alignIntro)
  }

  // V18 펼침 전환: 모바일 한 열 화면의 커버 문구·소개글 위치와 크기를 기억해 두었다가,
  // 폭이 1.18배 넘게 커지며 2열로 바뀌면 그 모습 그대로 오른쪽 화면 시작점에 복제본을 띄우고
  // 약 0.24초 머문 뒤 0.66초 동안 새 위치·크기로 옮김. 끝나면 복제본을 지우고 실제 요소를 다시 보임
  const record = (n) => {
    const r = n.getBoundingClientRect(), c = getComputedStyle(n), clone = n.cloneNode(true)
    if (n === copy) {
      // 개방 모션 도중이라도 원래 두 줄 문구로 복제
      clone.querySelector('.strong-type').innerHTML = 'Strong<br>Graphics<span class="red">.</span>'
      for (const sel of ['i', '.strong-type']) {
        const x = getComputedStyle(n.querySelector(sel)), y = clone.querySelector(sel)
        for (const k of ['fontFamily', 'fontSize', 'fontWeight', 'fontStyle', 'lineHeight', 'letterSpacing', 'display'])
          y.style[k] = x[k]
      }
    }
    for (const k of ['fontFamily', 'fontSize', 'fontWeight', 'fontStyle', 'lineHeight', 'letterSpacing', 'color', 'textAlign'])
      clone.style[k] = c[k]
    return { x: r.left, y: r.top + scrollY, w: r.width, h: r.height, clone }
  }
  const save = () => {
    if (root.dataset.eltDuo === '0' && innerWidth <= 760 && hero.getClientRects().length && !active.length) {
      fitMobile()
      saved = { width: innerWidth, copy: record(copy), intro: record(intro) }
    }
  }
  const cancelUnfold = () => {
    for (const v of active) {
      v.anim?.cancel()
      v.node.remove()
      v.target.style.visibility = ''
    }
    active = []
    delete root.dataset.eltUnfold
  }
  const rightOrigin = () => {
    const seg = viewportSegments()
    if (seg.length > 1) return Math.max(...seg.map((s) => s.left ?? s.x ?? 0))
    return innerWidth / 2
  }
  const unfold = (snap) => {
    cancelUnfold()
    root.dataset.eltUnfold = '1'
    const offset = rightOrigin()
    requestAnimationFrame(() => {
      if (root.dataset.eltDuo !== '1') return cancelUnfold()
      for (const [old, target] of [[snap.copy, copy], [snap.intro, intro]]) {
        const r = target.getBoundingClientRect(), node = old.clone
        const wrap = document.createElement('div')
        wrap.className = 'elt-transition-ghost'
        wrap.style.cssText = `left:${offset + old.x}px;top:${old.y - scrollY}px;width:${old.w}px;height:${old.h}px`
        for (const [k, v] of [['position', 'relative'], ['left', '0'], ['top', '0'], ['right', 'auto'], ['width', '100%'], ['height', 'auto'], ['transform', 'none'], ['margin', '0'], ['max-width', 'none']])
          node.style.setProperty(k, v, 'important')
        wrap.append(node)
        document.body.append(wrap)
        target.style.visibility = 'hidden'
        const dx = r.left - (offset + old.x), dy = r.top - (old.y - scrollY)
        const sx = r.width / Math.max(1, old.w), sy = r.height / Math.max(1, old.h)
        const moved = `translate(${dx}px,${dy}px) scale(${sx},${sy})`
        const anim = wrap.animate(
          [
            { transform: 'none', opacity: 1, offset: 0 },
            { transform: 'none', opacity: 1, offset: 0.23 },
            { transform: moved, opacity: 1, offset: 0.86 },
            { transform: moved, opacity: 0, offset: 1 }
          ],
          { duration: 1050, easing: 'cubic-bezier(.22,1,.36,1)', fill: 'forwards' }
        )
        const entry = { node: wrap, target, anim }
        active.push(entry)
        anim.onfinish = () => {
          target.style.visibility = ''
          wrap.remove()
          active = active.filter((v) => v !== entry)
          if (!active.length) delete root.dataset.eltUnfold
        }
      }
    })
  }

  const update = () => {
    const next = isDuoViewport(), was = root.dataset.eltDuo
    const snap = next && was === '0' && saved && innerWidth > saved.width * 1.18 && !reduced.matches ? saved : null
    if (!next) cancelUnfold()
    root.dataset.eltDuo = next ? '1' : '0'
    if (next) fitDuo()
    else fitMobile()
    alignIntro()
    if (!next) save()
    else if (snap) unfold(snap)
  }
  const queue = () => {
    cancelAnimationFrame(frame)
    frame = requestAnimationFrame(update)
  }
  // 스크롤 중에는 직전 모바일 배치를 계속 갱신, 전환 중 스크롤하면 전환을 끝냄
  const onScroll = () => (active.length ? cancelUnfold() : save())

  update()
  window.addEventListener('resize', queue)
  window.visualViewport?.addEventListener('resize', queue)
  window.addEventListener('scroll', onScroll, { passive: true })
  document.fonts?.ready.then(() => {
    queue()
    save()
  })
  const ro = new ResizeObserver(queueAlign)
  ro.observe(hero)
  ro.observe(copy)
  const mo = new MutationObserver(queueAlign)
  mo.observe(root, { attributes: true, attributeFilter: ['data-face'] })
  return () => {
    cancelAnimationFrame(frame)
    cancelAnimationFrame(alignFrame)
    cancelUnfold()
    ro.disconnect()
    mo.disconnect()
    window.removeEventListener('resize', queue)
    window.visualViewport?.removeEventListener('resize', queue)
    window.removeEventListener('scroll', onScroll)
    delete root.dataset.eltDuo
  }
}

// 원자 그래픽: 타원 3개는 각자 속도로 회전·변형, 위성 3개는 각자 궤도를 공전
function createOrbit(svg) {
  if (!svg) return () => {}
  const tracks = [...svg.querySelectorAll('.orbit-track')]
  const moons = [...svg.querySelectorAll('.orbit-moons circle')]
  const reduced = reducedMotion()
  const configs = [
    { base: 0, s: 0.13, v: 1.15, p: 0, rx: 105, ry: 35 },
    { base: 60, s: -0.083, v: -0.72, p: 2.2, rx: 126, ry: 45 },
    { base: 120, s: 0.057, v: 0.39, p: 4.4, rx: 145, ry: 53 }
  ]
  let elapsed = 0, last = 0, raf = 0
  const render = (t) => {
    configs.forEach((c, i) => {
      const a = c.base + (t * c.s * 180) / Math.PI + 22 * Math.sin(t * (0.19 + i * 0.07) + c.p)
      const ry = c.ry + 12 * Math.sin(t * (0.31 + i * 0.09) + c.p)
      const rx = c.rx + 5 * Math.sin(t * 0.23 + c.p)
      tracks[i].setAttribute('rx', rx)
      tracks[i].setAttribute('ry', ry)
      tracks[i].setAttribute('transform', `rotate(${a} 210 160)`)
      const phase = c.p + c.v * t + 0.23 * Math.sin(t * (0.63 + i * 0.12) + c.p)
      const r = (a * Math.PI) / 180, x = rx * Math.cos(phase), y = ry * Math.sin(phase)
      const cx = 210 + x * Math.cos(r) - y * Math.sin(r)
      const cy = 160 + x * Math.sin(r) + y * Math.cos(r)
      moons[i].setAttribute('cx', cx)
      moons[i].setAttribute('cy', cy)
      svg.querySelector('#eltMoonClip' + i + ' circle')?.setAttribute('cx', cx)
      svg.querySelector('#eltMoonClip' + i + ' circle')?.setAttribute('cy', cy)
      svg.querySelectorAll('[data-moon="' + i + '"]').forEach((el) => {
        el.setAttribute('cx', cx)
        el.setAttribute('cy', cy)
      })
    })
  }
  const frame = (now) => {
    // 탭이 숨겨졌거나 모션 감소 설정이면 시간을 멈춤
    if (last && !document.hidden && !reduced.matches) elapsed += Math.min((now - last) / 1000, 0.05)
    last = now
    render(elapsed)
    raf = requestAnimationFrame(frame)
  }
  render(0)
  raf = requestAnimationFrame(frame)
  return () => cancelAnimationFrame(raf)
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
    notices: [],
    latest: null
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
    // Gallery 페이지와 같은 프로젝트 목록(최신순). 커버 개방 모션과 Latest project가 함께 쓰도록 한 번만 요청
    fetchProjects() {
      if (!this.projectsRequest)
        this.projectsRequest = this.fetchArticleList({
          filter: { category: 'project', isActivated: true },
          sort: { publishedDate: -1 },
          limit: 500
        })
      return this.projectsRequest
    },
    // 커버 모션용: 프로젝트 대표 이미지 URL
    async fetchGalleryImages() {
      const list = await this.fetchProjects()
      return list
        .filter((p) => p.mainImg)
        .map((p) => `https://resize.samworks.io/crop/450/webp/${p.mainImg}`)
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
    this.fetchProjects()
      .then((list) => {
        this.latest = list.find((p) => p.mainImg) || list[0] || null
      })
      .catch(() => {})
    effect()
    this.stops = [
      createDotField(this.$refs.hero, this.$refs.canvas),
      createAperture(this.$refs.strong, () => this.fetchGalleryImages()),
      createDuoLayout({
        hero: this.$refs.hero,
        copy: this.$refs.copy,
        strong: this.$refs.strong,
        intro: this.$refs.intro,
        introSide: this.$refs.introSide
      }),
      createOrbit(this.$refs.orbit)
    ]
  },
  beforeUnmount() {
    this.stops?.forEach((stop) => stop())
  }
}
</script>

<style scoped>
/* 고정 헤더(#header, 높이 4rem)와 겹치지 않도록 헤더 높이만큼 띄움.
   margin은 상위 요소로 상쇄(collapse)되어 헤더까지 밀리므로 padding 사용 */
#home-content {
  padding-top: 4rem;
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
/* 커버 좌측 기준선 = 헤더 로고 좌측(--elt-edge) */
.hero-meta,
.hero-copy {
  position: absolute;
  left: var(--elt-edge);
  right: var(--elt-edge);
  pointer-events: none;
}
.hero-meta {
  font-size: 11px;
  letter-spacing: 0.08em;
  font-weight: 700;
  line-height: 1.5;
}
.hero-hint {
  bottom: 24px;
}
/* V12: 커버 상단 두 줄 슬로건 (헤더 로고는 그대로) */
.hero-brand {
  top: 24px;
  right: auto;
}
.elt-cover-slogan {
  display: block;
  font-family: Helvetica, Arial, sans-serif;
  font-size: clamp(10px, 1vw, 13px);
  font-weight: 500;
  line-height: 1.35;
  letter-spacing: 0;
  white-space: nowrap;
  width: max-content;
}
.hero-copy {
  top: 50%;
  transform: translateY(-50%);
  margin: 0;
  font-family: Helvetica, Arial, sans-serif;
  font-weight: 900;
  font-size: clamp(42px, 10vw, 150px);
  line-height: 0.85;
  letter-spacing: -0.075em;
}
/* "Small things," 는 세리프 고정 */
.hero-copy i {
  display: block;
  font-family: Didot, 'Bodoni MT', Georgia, serif;
  font-weight: 400;
  font-size: 0.71em;
  letter-spacing: -0.07em;
}
/* "strong graphics." 최종 서체: index.html이 새로고침마다 html[data-face]를 지정 */
.strong-type {
  display: block;
  max-width: 100%;
  font-family: Helvetica, Arial, sans-serif;
  font-weight: 900;
  line-height: 0.85;
  letter-spacing: -0.075em;
}
:root[data-face='wide'] .strong-type {
  font-family: 'Archivo Black', 'Arial Black', Arial, sans-serif;
  font-size: 0.92em;
}
:root[data-face='condensed'] .strong-type {
  font-family: Anton, Impact, 'Arial Narrow', sans-serif;
  font-weight: 400;
  letter-spacing: -0.025em;
  font-size: 1.07em;
}
:root[data-face='geometric'] .strong-type {
  font-family: 'Space Grotesk', Helvetica, Arial, sans-serif;
  font-weight: 700;
  letter-spacing: -0.085em;
}
/* v6 개방 모션 중 JS가 만드는 요소 (scoped 속성이 없으므로 :deep 사용) */
.strong-type :deep(.elt-aperture-line) {
  display: block;
  white-space: nowrap;
  transform-origin: left center;
  line-height: inherit;
}
.strong-type :deep(.elt-aperture-pair) {
  display: inline-block;
  white-space: nowrap;
  transform-origin: left center;
  vertical-align: baseline;
}
.strong-type :deep(.elt-aperture-window) {
  display: inline-block;
  width: 0;
  height: 0.76em;
  overflow: hidden;
  vertical-align: -0.025em;
  position: relative;
  letter-spacing: 0;
  line-height: 0;
}
/* 도형 틈: 포인트 컬러 */
.strong-type :deep(.elt-aperture-window svg) {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  color: var(--point-color);
}
.strong-type :deep(.elt-aperture-window img) {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  height: 100%;
  width: auto;
  max-width: none;
  object-fit: cover;
  aspect-ratio: 1.3;
  display: block;
}
@media (prefers-reduced-motion: reduce) {
  .strong-type :deep(.elt-aperture-window) {
    display: none;
  }
}
.hero-copy :deep(.red) {
  color: var(--point-color);
}

/* v6: 홈 본문은 화면 폭에 맞춤(좌우 여백 --elt-edge만 남김). 다른 페이지는 960px 칼럼 유지 */
#back-text,
#notice {
  width: calc(100% - 2 * var(--elt-edge));
  margin: 0 auto;
  padding: 0;
}
.orbitbox {
  position: relative;
  height: 340px;
  display: grid;
  place-items: center;
  border-top: 1px solid var(--line-color);
  border-bottom: 1px solid var(--line-color);
  margin: 45px 0 55px;
  overflow: hidden;
  color: var(--main-text-color);
}
.orbitbox svg.elt-orbit {
  height: 92%;
  max-width: 90%;
}
.orbit-track {
  fill: none;
  stroke: var(--main-text-color);
  stroke-width: 1.1;
}
/* 위성은 모두 선택된 포인트 컬러, 겹치는 면적은 흰색 */
.orbit-moons circle {
  fill: var(--point-color);
}
.orbit-overlap {
  fill: #fff;
}
/* 중앙 E: 흰색 고정, 라이트 모드에서는 검정 받침 */
.orbit-logo,
.orbit-logo path {
  fill: #fff;
}
.orbit-logo-back {
  fill: #272727;
}
@media (prefers-color-scheme: dark) {
  .orbit-logo-back {
    fill: transparent;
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
/* 공지 두 칸의 왼쪽 끝을 칼럼 기준선에 맞춤 */
#notice-desc .text-plane {
  margin-left: 0;
}
@media (max-width: 699px) {
  #notice-desc .text-plane {
    width: 100%;
  }
}
.orbit-end {
  left: auto;
  right: 0;
  top: auto;
  bottom: 16px;
}
@media (max-width: 760px) {
  #hero {
    height: clamp(400px, 65svh, 580px);
  }
  /* V10: 모바일 세로 화면 커버 문구 10% 확대 */
  .hero-copy {
    font-size: clamp(41.8px, 12.1vw, 90.2px);
  }
  .hero-meta {
    font-size: clamp(9px, 2.2vw, 11px);
  }
  .orbitbox {
    height: 260px;
  }
}
/* V14: 궤도 그래픽 다음 최신 프로젝트. 한 열 화면에서는 시안대로 제목 줄만 보이고, 2열에서 이미지가 칸을 채움 */
.elt-feature-grid {
  display: block;
}
.elt-latest {
  border-top: 1px solid var(--line-color);
  border-bottom: 1px solid var(--line-color);
  padding: 14px 0;
  margin: 45px 0 55px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-width: 0;
}
.elt-latest-heading {
  font-size: 11px;
  letter-spacing: 0.08em;
  font-weight: 700;
}
.elt-latest-link {
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
  min-height: 0;
  color: inherit;
  text-decoration: none;
}
.elt-latest-media {
  flex: 1;
  min-height: 0;
  width: 100%;
  position: relative;
  overflow: hidden;
}
.elt-latest-media img {
  position: absolute;
  inset: 0;
  display: block;
  width: 100%;
  height: 100%;
  max-height: none;
  object-fit: cover;
  object-position: center;
}
.elt-latest-caption {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  font-size: 14px;
  font-weight: 700;
}
.elt-latest-title {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* V18: 한 열 화면에서는 커버(전체 폭) 아래 소개글 */
.elt-opening {
  display: contents;
}
.elt-intro-side {
  width: calc(100% - 2 * var(--elt-edge));
  margin: 0 auto;
}
@media (max-width: 760px) {
  /* V18 모바일: 커버 문구 13.9vw(약 15% 확대, 넘치면 JS가 --elt-mobile-fit으로 축소), 세로 60% 위치 */
  :root[data-elt-duo='0'] .hero-copy {
    font-size: var(--elt-mobile-fit, clamp(46px, 13.9vw, 104px));
    top: 60%;
  }
  /* 소개글 약 15% 확대 */
  :root[data-elt-duo='0'] #intro-desc {
    font-size: clamp(25px, 6vw, 39px);
    line-height: 1.35;
  }
}

/* V14~V17: 2열(DUO) 배치. 조건은 createDuoLayout 참고. 좌우 여백은 헤더 로고와 같은 --elt-edge */
:root[data-elt-duo='1'] .elt-opening {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--elt-duo-gap);
  width: calc(100% - 2 * var(--elt-edge));
  margin: 0 auto;
  align-items: center;
}
:root[data-elt-duo='1'] #hero {
  height: clamp(360px, 39vw, 580px);
  min-width: 0;
  margin-bottom: 0;
}
:root[data-elt-duo='1'] .hero-meta,
:root[data-elt-duo='1'] .hero-copy {
  left: 0;
  right: 0;
}
:root[data-elt-duo='1'] .hero-copy {
  font-size: var(--elt-duo-font, 7vw);
}
:root[data-elt-duo='1'] .hero-copy i {
  white-space: nowrap;
}
:root[data-elt-duo='1'] .strong-type {
  white-space: normal;
}
:root[data-elt-duo='1'] .hero-hint {
  display: none;
}
/* V17: 소개글 아래쪽 끝을 "Graphics." 아래쪽 끝(--elt-intro-bottom)에 맞춤 */
:root[data-elt-duo='1'] .elt-intro-side {
  width: 100%;
  margin: 0;
  min-width: 0;
  align-self: stretch;
  display: flex;
  align-items: flex-end;
  padding-bottom: var(--elt-intro-bottom, 0px);
  box-sizing: border-box;
}
:root[data-elt-duo='1'] #intro-desc {
  width: 100%;
  max-width: none;
  margin: 0;
  font-size: clamp(19px, 2.65vw, 44px);
  line-height: 1.4;
  overflow-wrap: anywhere;
}
:root[data-elt-duo='1'] .elt-feature-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--elt-duo-gap);
  align-items: stretch;
  margin: 0 0 72px;
}
:root[data-elt-duo='1'] .orbitbox,
:root[data-elt-duo='1'] .elt-latest {
  height: clamp(220px, 25vw, 340px);
  margin: 0;
  min-width: 0;
}
:root[data-elt-duo='1'] .orbitbox svg.elt-orbit {
  max-width: 90%;
  height: 86%;
}
:root[data-elt-duo='1'] #nav-desc,
:root[data-elt-duo='1'] #notice-desc {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: var(--elt-duo-gap);
}
:root[data-elt-duo='1'] #nav-desc .nav-box,
:root[data-elt-duo='1'] #nav-desc .nav-box:last-child {
  margin: 0.75rem 0;
}
/* 좁은 2열(600~760px)에서 "Explore the project"가 두 줄로 꺾이지 않도록 글자 칸을 화살표 앞까지 넓힘 */
:root[data-elt-duo='1'] #nav-desc .text-plane {
  grid-column: 1 / span 11;
  white-space: nowrap;
}
:root[data-elt-duo='1'] #notice-head {
  width: calc((100% - var(--elt-duo-gap)) / 2);
  box-sizing: border-box;
}
:root[data-elt-duo='1'] #notice-desc .text-plane {
  width: auto;
  margin: 0.25rem 0 0;
}
/* V16: 1920px 이상 넓은 화면 */
@media (min-width: 1920px) {
  :root[data-elt-duo='1'] #hero {
    height: clamp(580px, 32vw, 850px);
  }
  :root[data-elt-duo='1'] .orbitbox,
  :root[data-elt-duo='1'] .elt-latest {
    height: clamp(340px, 21vw, 600px);
  }
  :root[data-elt-duo='1'] #intro-desc {
    font-size: clamp(44px, 2.65vw, 76px);
  }
}
/* V18 펼침 전환 중 */
:root[data-elt-unfold='1'] #hero {
  overflow: visible;
  z-index: 2;
}
</style>
