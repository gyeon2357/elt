<template>
  <header id="header" :class="{ 'is-home': route.path === '/' }">
    <!-- 로고: 1440px 이상 가로형 워드마크, 그 미만 E 심볼 (style.css 2027 V2 블록) -->
    <h1 id="header-left"
        class="header-col">
      <RouterLink to="/"
                  id="home-link"
                  title="Back to home"
                  aria-label="Every Little Thing 홈">
        <img class="elt-symbol"
             src="/assets/img/elt-symbol.svg"
             alt="" />
        <img class="elt-wordmark"
             src="/assets/img/elt-wordmark.svg"
             alt="Every Little Thing" />
      </RouterLink>
    </h1>

    <!-- 900px 이상: 본문 칼럼과 같은 좌우 기준선에 메뉴 배치 -->
    <nav class="elt-desktop-nav">
      <div id="header-center">
        <span>Project</span>
        <span>&lpar;</span>
        <RouterLink to="/project/list/"
                    id="list-link"
                    class="header-plane header-link main-title-text">List</RouterLink>
        <span>&#124;</span>
        <RouterLink to="/project/gallery/"
                    id="gallery-link"
                    class="header-plane header-link main-title-text">Gallery</RouterLink>
        <span>&rpar;</span>
        <RouterLink to="/weeklyzine/"
                    id="weeklyzine-link"
                    class="header-plane header-link main-title-text">Weeklyzine</RouterLink>
      </div>

      <div id="header-right">
        <RouterLink to="/notice/"
                    id="about-link"
                    class="header-plane header-link main-title-text">Notice</RouterLink>
        <span>|</span>
        <RouterLink to="/about/"
                    id="about-link"
                    class="header-plane header-link main-title-text">About</RouterLink>
      </div>
    </nav>

    <!-- 900px 미만: E 심볼 + 햄버거 -->
    <div class="mobile-menu">
      <input id="menu__toggle"
             type="checkbox"
             aria-label="메뉴 열기" />
      <label class="menu__btn"
             for="menu__toggle">
        <span></span>
      </label>

      <ol class="menu__box">
        <div class="header-col header-center">
          <span>Project:</span>

          <div class="mobile__project">
            <RouterLink to="/project/list/"
                        id="list-link"
                        class="header-plane header-link main-title-text"><span class="elt-icon elt-icon-list mobile__icon__1"></span>List&nbsp;view&nbsp;</RouterLink>
          </div>
          <div class="mobile__project">
            <RouterLink to="/project/gallery/"
                        id="gallery-link"
                        class="header-plane header-link main-title-text"><span class="elt-icon elt-icon-gallery mobile__icon__2"></span>Gallery&nbsp;view&nbsp;</RouterLink>
          </div>
        </div>

        <div class="header-col header-center">
          <RouterLink to="/weeklyzine/"
                      id="weeklyzine-link"
                      class="header-plane header-link main-title-text">Weeklyzine</RouterLink>
        </div>

        <div id=""
             class="header-col header-right">
          <RouterLink to="/notice/"
                      id="about-link"
                      class="header-plane header-link main-title-text">Notice</RouterLink>

          <RouterLink to="/about/"
                      id="about-link"
                      class="header-plane header-link main-title-text">About</RouterLink>
        </div>
      </ol>
    </div>

    <button id="scroll-to-top"
            class="main-title-text text-plane">
      <!-- <img id="scroll" fetchpriority="high" src="/assets/img/backtotop.svg" /> -->
      <p id="scroll">top</p>
    </button>
  </header>
</template>

<script setup>
import { RouterLink, useRoute } from 'vue-router'

const route = useRoute()
</script>
