<script setup>
import { ref } from 'vue'

const pageTitle = '동물의 왕국에 온 것을 환영한다.'
const noteTitle = '의견 제출란'
const notePlaceholder =
  '여기다가 의견 쓰면 돼.'

const pages = [
  {
    id: '환영함',
    label: '너는 무슨 동물이 어울릴까?',
    title: '진드기, 바퀴벌레, 굼벵이, 거머리, 똥 --> 이 중에 골라라.',
    mood: '오늘의 기분 : 아마 넌 기분이 좋을거다. ',
    content:
      'ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ',
    note: '',
  },
  {
    id: '오늘의 밥',
    label: '오늘 밥 뭐먹을래?',
    title: '존맛탱인걸로 골라봐',
    mood: '든든한걸 먹고 싶으니까, 고려해.',
    content:
      '학교 끝나고 바로 밥먹을거임?',
    note: '',
  },
  {
    id: '오늘의 배그',
    label: '오늘 배그 할거임?',
    title: '9주년 이벤트 해야함.',
    mood: '우리 배그 많이 해야 밀수품 뽑아',
    content:
      '꼭 해야해 !',
    note: '',
  },
]

const selectedPage = ref(pages[0])

function openPage(page) {
  selectedPage.value = page
}
</script>

<template>
  <div class="page-shell">
    <div class="content-wrap">
      <header class="topbar">
        <div class="hero-copy">
          <p class="eyebrow">MY DIARY</p>
          <h1>{{ pageTitle }}</h1>
        </div>
        <nav class="menu">
          <button
            v-for="page in pages"
            :key="page.id"
            :class="['menu-button', { active: selectedPage.id === page.id }]"
            @click="openPage(page)"
          >
            {{ page.label }}
          </button>
        </nav>
      </header>

      <main class="diary-card">
        <p class="date">{{ selectedPage.title }}</p>
        <h2>{{ selectedPage.label }}</h2>
        <p class="mood">{{ selectedPage.mood }}</p>
        <p class="content">{{ selectedPage.content }}</p>

        <section class="note-box">
          <h3>{{ noteTitle }}</h3>
          <textarea
            v-model="selectedPage.note"
            class="note-input"
            :placeholder="notePlaceholder"
          />
        </section>
      </main>
    </div>
  </div>
</template>

<style scoped>
:global(body) {
  margin: 0;
  font-family: "Malgun Gothic", sans-serif;
  background:
    radial-gradient(circle at top, rgba(102, 145, 214, 0.28), transparent 28%),
    linear-gradient(180deg, #0d1b2a 0%, #132238 48%, #1b2f4a 100%);
  color: #e7eef8;
}

:global(#app) {
  min-height: 100vh;
}

.page-shell {
  min-height: 100vh;
  padding: 32px;
  box-sizing: border-box;
}

.content-wrap {
  max-width: 1120px;
  margin: 0 auto;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 20px;
  margin-bottom: 24px;
}

.hero-copy {
  max-width: 520px;
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 12px;
  letter-spacing: 0.18em;
  color: #8ba8cf;
}

h1 {
  margin: 0;
  font-size: 40px;
}

.menu {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: flex-end;
}

.menu-button {
  border: 0;
  border-radius: 999px;
  padding: 12px 18px;
  background: rgba(214, 228, 255, 0.12);
  color: #d9e6fb;
  font-size: 15px;
  cursor: pointer;
  box-shadow: 0 10px 22px rgba(3, 10, 24, 0.24);
}

.menu-button.active {
  background: #5d83c2;
  color: #08111f;
}

.diary-card {
  background: rgba(15, 28, 46, 0.78);
  border: 1px solid rgba(133, 166, 214, 0.16);
  border-radius: 28px;
  padding: 36px;
  box-shadow: 0 24px 48px rgba(2, 8, 20, 0.36);
  backdrop-filter: blur(12px);
}

.date {
  margin: 0 0 8px;
  color: #8fb0df;
}

h2 {
  margin: 0 0 10px;
  font-size: 32px;
}

.mood {
  margin: 0 0 18px;
  font-weight: 700;
}

.content {
  margin: 0;
  font-size: 18px;
  line-height: 1.8;
}

.note-box {
  margin-top: 28px;
  border-radius: 20px;
  padding: 22px;
  background: rgba(118, 148, 194, 0.08);
}

.note-box h3,
.note-box p {
  margin: 0;
}

.note-input {
  width: 100%;
  min-height: 180px;
  margin-top: 14px;
  border: 0;
  border-radius: 18px;
  padding: 18px;
  box-sizing: border-box;
  resize: vertical;
  background: rgba(7, 16, 31, 0.82);
  color: #eff5ff;
  font: inherit;
  line-height: 1.7;
  outline: none;
  border: 1px solid rgba(139, 168, 207, 0.16);
}

.note-input::placeholder {
  color: #7f97bb;
}

.note-input:focus {
  box-shadow: 0 0 0 2px rgba(93, 131, 194, 0.28);
}

@media (max-width: 720px) {
  .page-shell {
    padding: 18px;
  }

  .topbar {
    flex-direction: column;
  }

  .menu {
    justify-content: flex-start;
  }

  h1 {
    font-size: 32px;
  }

  .diary-card {
    padding: 24px;
  }
}
</style>
