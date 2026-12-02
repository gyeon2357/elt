<script setup>
// import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
  <!-- <span class="flex-center">
    <canvas id="springydemo"></canvas>
  </span> -->
  <div id="home-content" data-namespace="home">
    <!-- 2027 커버: 커서를 따라 움직이는 점 캔버스. V12: 상단 워드마크 자리에 두 줄 슬로건 -->
    <section id="hero" ref="hero">
      <canvas ref="canvas" aria-hidden="true"></canvas>
      <div class="hero-meta hero-brand" ref="brand">
        <span class="elt-cover-slogan" ref="slogan">every.little.thing<br />is gona be Alright.</span>
      </div>
      <h2 class="hero-copy" ref="copy">
        <i ref="small">Small things,</i><span class="strong-type" ref="strong">Strong<br />Graphics<span class="red">.</span></span>
      </h2>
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
  const hero = el.closest('#hero')
  const isHalf = () => hero?.dataset.eltHalf === '1'
  const shuffle = (a) => {
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1))
      ;[a[i], a[j]] = [a[j], a[i]]
    }
    return a
  }
  // 폴더블 반 접힘(가로 분할) 배치 중에는 모션을 쉼
  const visible = () =>
    !stopped && el.isConnected && el.getClientRects().length > 0 && !document.hidden && !isHalf()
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
        // 반 접힘으로 바뀐 경우 문구는 그쪽 스크립트가 다시 그림
        if (!isHalf()) el.innerHTML = original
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
    if (playing && !isHalf()) el.innerHTML = original
  }
}

// V12 Duo(폴더블) 펼침 모션: 화면이 두 영역(viewport segments)으로 바뀌거나
// 터치 기기에서 폭이 1.55배·180px 이상 급증하면, 펼치기 전 한 화면일 때의 위치·글자 크기를
// 오른쪽 화면 기준으로 260ms 유지한 뒤 760ms 동안 새 위치·크기로 이동.
// 힌지 각도는 읽지 않음. 일반 데스크톱 창 크기 조절에는 동작하지 않음
function viewportSegments() {
  try {
    return Array.from(window.visualViewport?.segments || window.getWindowSegments?.() || []).sort(
      (a, b) => a.left - b.left
    )
  } catch (e) {
    return []
  }
}
function createDuoOpening(hero, copy, brand, slogan) {
  if (!hero || !copy || !brand || !slogan || typeof ResizeObserver === 'undefined') return () => {}
  const reduced = reducedMotion()
  let timer = 0, animations = [], generation = 0, active = false
  const geometry = () => {
    const c = getComputedStyle(copy), l = getComputedStyle(brand)
    return {
      width: hero.clientWidth,
      cx: parseFloat(c.left) || 0,
      lx: parseFloat(l.left) || 0,
      cy: parseFloat(c.top) || 0,
      ly: parseFloat(l.top) || 0,
      font: parseFloat(c.fontSize),
      sloganWidth: slogan.getBoundingClientRect().width,
      copyWidth: copy.clientWidth
    }
  }
  let previous = geometry(), wasDual = viewportSegments().length > 1
  const cancel = () => {
    generation++
    clearTimeout(timer)
    animations.forEach((a) => a.cancel())
    animations = []
    copy.style.removeProperty('right')
    active = false
  }
  const opening = (old) => {
    if (reduced.matches || !hero.getClientRects().length) return
    cancel()
    const token = generation
    active = true
    const target = geometry(), rect = hero.getBoundingClientRect(), seg = viewportSegments()
    const origin = Math.max(0, seg.length > 1 ? seg[1].left - rect.left : target.width - old.width)
    const hold = {
      copy: { translate: `${origin + old.cx - target.cx}px ${old.cy - target.cy}px`, fontSize: old.font + 'px', width: old.copyWidth + 'px' },
      brand: { left: origin + old.lx + 'px', top: old.ly + 'px' },
      slogan: { width: old.sloganWidth + 'px' }
    }
    const end = {
      copy: { translate: '0px 0px', fontSize: target.font + 'px', width: target.copyWidth + 'px' },
      brand: { left: target.lx + 'px', top: target.ly + 'px' },
      slogan: { width: target.sloganWidth + 'px' }
    }
    const items = [
      [copy, hold.copy, end.copy],
      [brand, hold.brand, end.brand],
      [slogan, hold.slogan, end.slogan]
    ]
    // 문구 위치는 left·top 대신 translate로 이동
    // (WebKit은 font-size와 함께 애니메이션하는 left·top을 무시함). 오른쪽 고정은 애니메이션 동안만 해제
    copy.style.right = 'auto'
    // 펼치기 전 한 화면일 때의 크기·좌표를 오른쪽 화면에서 그대로 유지
    animations = items.map(([e, a]) => e.animate([a, a], { duration: 260, fill: 'both' }))
    timer = setTimeout(() => {
      if (token !== generation || !active) return
      const held = animations
      animations = items.map(([e, a, b]) =>
        e.animate([a, b], { duration: 760, easing: 'cubic-bezier(.22,1,.36,1)', fill: 'both' })
      )
      held.forEach((a) => a.cancel())
      Promise.allSettled(animations.map((a) => a.finished)).then(() => {
        if (token === generation) cancel()
      })
    }, 260)
  }
  const changed = () => {
    if (hero.dataset.eltHalf === '1') {
      cancel()
      return
    }
    const width = hero.clientWidth
    if (!width) return
    const dual = viewportSegments().length > 1, old = previous
    const touch = matchMedia('(pointer:coarse)').matches || navigator.maxTouchPoints > 0
    if ((dual && !wasDual) || (touch && old.width >= 280 && width >= old.width * 1.55 && width - old.width >= 180))
      opening(old)
    else if (width < old.width * 0.7) cancel()
    if (!active) previous = geometry()
    else if (width !== old.width) previous = { ...old, width }
    wasDual = dual
  }
  const ro = new ResizeObserver(changed)
  ro.observe(hero)
  window.visualViewport?.addEventListener('resize', changed)
  return () => {
    cancel()
    ro.disconnect()
    window.visualViewport?.removeEventListener('resize', changed)
  }
}

// V12 반 접힘(가로 분할) 배치: 폴더블이 접힘 자세(device posture: folded)이고 화면이 좌우 두 영역이면
// "Small things,"는 왼쪽 화면, "Strong Graphics."는 오른쪽 화면에 한 줄로 배치. 힌지 각도 감지는 아님
function createHalfPosture(hero, copy, small, strong) {
  if (!hero || !copy || !small || !strong || typeof ResizeObserver === 'undefined') return () => {}
  const reduced = reducedMotion()
  const posture = navigator.devicePosture
  const folded = matchMedia('(device-posture: folded)')
  let half = false, animations = []
  const stacked = strong.innerHTML
  const horizontal = 'Strong Graphics<span class="red">.</span>'
  const isHalf = () => {
    const seg = viewportSegments()
    return (
      (posture?.type === 'folded' || folded.matches) &&
      ((seg.length > 1 && Math.abs(seg[1].left - seg[0].left) > 100) ||
        matchMedia('(horizontal-viewport-segments: 2)').matches)
    )
  }
  // 두 줄이 각 화면 폭 안에 들어오도록 글자 크기를 최대 6번 줄여 맞춤
  const fit = () => {
    if (!half) return
    const seg = viewportSegments(), rect = hero.getBoundingClientRect()
    const left = seg.length > 1 ? seg[0].right - rect.left : hero.clientWidth / 2
    const right = seg.length > 1 ? seg[1].left - rect.left : hero.clientWidth / 2
    const g = parseFloat(getComputedStyle(copy).left) || 24
    copy.style.setProperty('--elt-half-font', Math.min(76, hero.clientWidth * 0.075) + 'px')
    strong.style.marginLeft = '0px'
    for (let i = 0; i < 6; i++) {
      const a = small.getBoundingClientRect().width, b = strong.getBoundingClientRect().width
      const f = parseFloat(getComputedStyle(copy).fontSize)
      const ratio = Math.min(1, (left - 2 * g) / Math.max(a, 1), (hero.clientWidth - right - 2 * g) / Math.max(b, 1))
      if (ratio >= 0.999) break
      copy.style.setProperty('--elt-half-font', Math.max(12, f * ratio * 0.98) + 'px')
    }
    copy.style.justifyContent = 'flex-start'
    strong.style.marginLeft = Math.max(0, right - small.getBoundingClientRect().width - 20) + 'px'
  }
  const update = () => {
    const next = isHalf()
    if (next === half) {
      fit()
      return
    }
    animations.forEach((a) => a.cancel())
    animations = []
    const before = [small, strong].map((e) => e.getBoundingClientRect())
    half = next
    hero.dataset.eltHalf = half ? '1' : '0'
    strong.innerHTML = half ? horizontal : stacked
    copy.style.justifyContent = ''
    strong.style.marginLeft = ''
    copy.style.removeProperty('--elt-half-font')
    fit()
    if (!reduced.matches) {
      ;[small, strong].forEach((e, i) => {
        const after = e.getBoundingClientRect()
        animations.push(
          e.animate(
            [
              { transform: `translate(${before[i].left - after.left}px,${before[i].top - after.top}px)` },
              { transform: 'translate(0,0)' }
            ],
            { duration: 760, easing: 'cubic-bezier(.22,1,.36,1)' }
          )
        )
      })
    }
  }
  posture?.addEventListener?.('change', update)
  folded.addEventListener?.('change', update)
  window.visualViewport?.addEventListener('resize', update)
  const ro = new ResizeObserver(update)
  ro.observe(hero)
  update()
  return () => {
    animations.forEach((a) => a.cancel())
    posture?.removeEventListener?.('change', update)
    folded.removeEventListener?.('change', update)
    window.visualViewport?.removeEventListener('resize', update)
    ro.disconnect()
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
    // 커버 모션용: Gallery 페이지와 같은 프로젝트 목록의 대표 이미지 URL
    async fetchGalleryImages() {
      const list = await this.fetchArticleList({
        filter: { category: 'project', isActivated: true },
        sort: { publishedDate: -1 },
        limit: 500
      })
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
    effect()
    this.stops = [
      createDotField(this.$refs.hero, this.$refs.canvas),
      createAperture(this.$refs.strong, () => this.fetchGalleryImages()),
      createDuoOpening(this.$refs.hero, this.$refs.copy, this.$refs.brand, this.$refs.slogan),
      createHalfPosture(this.$refs.hero, this.$refs.copy, this.$refs.small, this.$refs.strong),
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
/* V12 반 접힘 배치: 두 줄을 좌우 화면에 한 줄씩 */
#hero[data-elt-half='1'] .hero-copy {
  width: auto;
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 20px;
  white-space: nowrap;
  font-size: var(--elt-half-font, clamp(24px, 5vw, 76px));
}
#hero[data-elt-half='1'] .hero-copy i,
#hero[data-elt-half='1'] .strong-type {
  flex: none;
  display: block;
  white-space: nowrap;
  max-width: none;
}
</style>
