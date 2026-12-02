<template>
  <footer id="footer" :class="{ 'is-home': route.path === '/' }">
    <div id="footer-contact-credits">
      <div class="footer-col">
        <a class="out main-title-text text-plane text-plane-is-link footer-title">Social</a>
        <a
          href="https://www.instagram.com/everylittlething_graphic/"
          target="_blank"
          class="out main-title-text text-plane text-plane-is-link"
          >Instagram</a
        >
        <a
          href="https://www.facebook.com/e.littlething/"
          target="_blank"
          class="out main-title-text text-plane text-plane-is-link"
          >Facebook</a
        >
        <a
          href="https://www.behance.net/everylittlething"
          target="_blank"
          class="out main-title-text text-plane text-plane-is-link"
          >Behance</a
        >
      </div>

      <div class="footer-col">
        <a class="out main-title-text text-plane text-plane-is-link footer-title">Contact</a>
        <a
          href="mailto:design@everylittlething.co.kr?subject=문의하기"
          class="out main-title-text text-plane text-plane-is-link"
          >design@everylittlething.co.kr</a
        >
        <a
          href="mailto:graphic@everylittlething.co.kr?subject=문의하기"
          class="out main-title-text text-plane text-plane-is-link"
          >graphic@everylittlething.co.kr</a
        >
        <span class="out main-title-text text-plane">Copyright © everylittlething</span>
      </div>
    </div>
  </footer>
</template>
<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const isCurrentAboutPage = computed(() => route.path.startsWith('/about'))
</script>

<style scoped>
#footer {
  position: relative;
  height: 8rem;

  font-family: var(--display-font);
  letter-spacing: 0.00125rem;
  /* 2027 V2: 좌우 여백 대신 내부 칼럼을 본문 칼럼(--elt-column)과 같은 폭으로 맞춤 */
  padding: 80px 0 var(--gutter-size) 0;
  z-index: 1;
}

#footer-contact-credits {
  width: var(--elt-column);
  margin: 0 auto;
  display: grid;
  /* 홈의 More About Us / Explore 두 칸과 같은 2분할 */
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  column-gap: 0.75rem;
  row-gap: 1rem;
  position: relative;
  z-index: 2;
}
/* v6: 홈에서는 홈 본문과 같이 화면 폭에 맞춤(좌우 여백 --elt-edge만 남김) */
#footer.is-home #footer-contact-credits {
  width: calc(100% - 2 * var(--elt-edge));
}

.footer-col {
  padding: 0;
  min-width: 0;
  overflow-wrap: anywhere;
  font-size: 1rem;
  line-height: 1.4;
}

.footer-col a {
  cursor: pointer;
}

.footer-col:nth-child(1) {
  grid-column: 1;
  grid-row: 1;
}

.footer-col:nth-child(2) {
  grid-column: 2;
  grid-row: 1;
}

.footer-col a:first-child {
  /* 밑줄이 칼럼 밖으로 나가지 않도록 좌우 음수 여백 제거 */
  margin-left: 0;
  margin-right: 0;
  padding-left: 0;
  padding-right: 0;
  font-weight: 700;
  border-bottom: 1px solid var(--line-color);
  margin-bottom: 0.75rem;

  cursor: inherit;

  user-select: none;
  -moz-user-select: none;
  -webkit-user-drag: none;
  -webkit-user-select: none;
  -ms-user-select: none;
}

.footer-col a:not(:first-child) {
  width: fit-content;
}

.footer-col a:first-child:hover {
  color: inherit;
  text-decoration: none;
}

.footer-col span {
  padding-top: 1.25rem;
  font-style: italic;
  font-size: 0.625rem;
  letter-spacing: 0.0125rem;

  margin-bottom: 1rem;
}

#footer-contact-credits figure {
  grid-column: 1 / span 8;
  grid-row: 2;
  height: 50vh;
  filter: saturate(0);
}

#footer-contact-credits figure img {
  border-radius: 0;
  object-fit: fill;
}

.footer-end-col {
  flex-direction: row;
  align-items: flex-end;
}

.contact-links-list a.main-title-text {
  display: inline-block;
}

#footer-title {
  font-family: var(--display-font);
  font-weight: 700;
  line-height: 1.2;

  margin: calc(var(--height-space) * 0.25) -2em 0 -2em;
  padding: 0 1em;
  text-align: center;

  font-weight: normal;
  font-size: 3rem;
  position: relative;
  z-index: 1;
  display: flex;
  justify-content: center;
}

#footer-title .main-title-text {
  margin: -0.1em;
  padding: 0.1em 0.5em 0.1em 0.1em;
}

#footer-title .main-title-text:last-child {
  padding: 0.1em;
}

@media (max-width: 699px) {
  #footer {
    height: 18rem;
    padding: calc(var(--height-space) / 2) 0 var(--gutter-size) 0;
    margin-bottom: 0;
  }

  #footer-contact-credits {
    display: block !important;
    margin: 0 auto !important;
    padding-bottom: 1rem;
  }

  .footer-col {
    font-size: 1rem;
    line-height: 1.5;
    margin: calc(var(--height-space) * 0.25) 0;
    padding: 0 !important;
  }

  .footer-col .fonts-credits:first-of-type {
    margin: 0 0 calc(var(--height-space) * 0.25) 0;
  }

  .footer-end-col {
    display: block;
  }

  .fonts-credits .text-plane,
  .footer-end-col .text-plane,
  #scroll-to-top {
    margin: -0.5em;
    padding: 0.5em;
  }

  .footer-end-col .text-plane.text-plane-has-link {
    display: block;
    margin: -0.5em -0.5em calc(var(--height-space) * 0.25 - 0.5em) -0.5em;
  }

  #footer-title {
    font-size: 4.875rem;
    margin: 0 -1em;
    flex-wrap: wrap;
  }

  #footer-title .main-title-text {
    padding: 0.25em;
    margin: -0.25em;
  }

  #footer-title .main-title-text:first-of-type {
    padding: 0.25em 0.75em 0.25em 0.25em;
  }

  #footer-title .main-title-text:last-child {
    padding: 0.25em;
  }

  #footer-title .main-title-text:last-of-type {
    flex-basis: 100%;
  }

  .footer-col span {
    font-size: 0.875rem;
    padding-top: 1rem;
  }
}
</style>

