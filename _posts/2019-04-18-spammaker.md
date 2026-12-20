---
layout: post
title: "스팸체 생성기"
date: 2019-04-18 14:00:30 +0900
category: workroom
excerpt: "글귀를 스팸체, 한국인전용체로 바꿔주는 미니 웹앱입니다."
---

<style>
.spam-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 12px; margin: 20px 0; }
.spam-card { background: var(--card); border: 1px solid var(--line); border-radius: 10px; padding: 16px 18px; }
.spam-card__label { font-size: 13px; font-weight: 700; color: var(--accent); margin-bottom: 8px; }
.spam-card__desc { margin: 0 0 10px; color: var(--ink-soft); }
.spam-card__sample {
  font-family: "SF Mono", Menlo, Consolas, monospace;
  font-size: 0.92em;
  background: var(--code-bg);
  border-radius: 8px;
  padding: 10px 12px;
  white-space: nowrap;
  overflow-x: auto;
  line-height: 1.6;
}
.spam-frame { border: 1px solid var(--line, #e8eaf0); border-radius: 10px; overflow: hidden; margin: 20px 0 24px; }

/* 모바일: 카드 박스를 한 겹 아예 없애고(배경/테두리/패딩 제거) 구분선만 남겨
   .post > .spam-card > .spam-card__sample로 3겹 쌓이던 패딩을 2겹으로 줄임 */
@media (max-width: 600px) {
  .spam-grid { gap: 4px; }
  .spam-card {
    background: none;
    border: none;
    border-radius: 0;
    padding: 14px 0;
  }
  .spam-card + .spam-card { border-top: 1px solid var(--line); }
  .spam-card__sample { padding: 8px 10px; font-size: 0.88em; }
  .spam-frame { border: none; border-radius: 0; margin: 16px 0 20px; }
}
</style>

<div class="spam-frame">
  <iframe src="/assets/workroom/spammaker/widget.html" width="100%" height="540" frameborder="0" allow="clipboard-read" style="display:block;"></iframe>
</div>

> 💡 전에 운영하던 mingpd.github.io에서 마이그레이션된 도구입니다.
{: .migration-notice}

## 기능 소개

<div class="spam-grid">
  <div class="spam-card">
    <div class="spam-card__label">스팸체</div>
    <p class="spam-card__desc">스팸체를 만들 수 있습니다.</p>
    <div class="spam-card__sample">亼✣팸ღㅊㅔ✽를✚만✬들✏㐃✺있✪습L1딻.✮</div>
  </div>
  <div class="spam-card">
    <div class="spam-card__label">한국인전용체</div>
    <p class="spam-card__desc">한국인만 읽을 수 있는 글을 만들 수 있습니다.</p>
    <div class="spam-card__sample">한국읹많 읽읊 수 있늕 글읊 많들 쑮 있습니땂.</div>
  </div>
</div>

## 변환 규칙

| 규칙 | 예시 |
| --- | --- |
| 가능한 경우 한글을 가로로 쪼개자. | 스위치 → 스우ㅣㅊㅣ |
| 쪼개진 자모를 특문으로 바꾸자. | ㄱㅏㄴㅏ → 7r ㄴr |
| 초성, 종성을 복잡하게 바꾸자. | 치킨먹자 → 칧킪먻짞 |
| 공백을 특수문자로 채우자. | 연결 고리 → 연결✦고리 |
| 공백이 아니어도 특정 확률로 특문을 넣자. | 동해물과백두 → 동해물✿과❅백♛➳두 |
| 영문자를 전각으로 바꾸자. | abc → ａｂｃ |
| 숫자를 전각으로 바꾸거나 특문으로 바꾸자. | 123 → 丨己彐 |
| 위를 다 하고도 바꿀 수 있다면 바꾸자. | 스고 → 亼卫 |

위 규칙 중 한글을 다루는 부분의 원리가 궁금하다면 [한글 유니코드를 초성, 중성, 종성으로 쪼개자](/posts/2019/04/unicode-hangle/)를 참고해주세요.

## 동작 방식과 특징

스팸체 생성기는 별도의 백엔드 서버 없이 브라우저에서 즉시 동작하는 클라이언트 사이드 도구입니다. 2019년 당시 Kotlin으로 작성한 변환 로직을 JavaScript로 컴파일해(`kotlin2js`) 정적 페이지에 올렸기 때문에, 입력한 문장이 외부 서버로 전송되지 않고 기기 내부에서만 안전하게 변환됩니다.

1. **스팸체 변환**: 입력된 한글 음절(`0xAC00`–`0xD7A3`)을 초성·중성·종성 인덱스로 분해한 뒤, 자모를 유사한 형태의 특수문자·한자·전각 영문자로 치환하고 단어 사이에 랜덤 기호를 삽입해 필터링 우회 스타일의 문장을 만듭니다.
2. **한국인전용체 변환**: 초성·중성·종성을 한국인 독자만 문맥으로 읽을 수 있는 희귀 조합이나 유사 형태 음절로 바꾸어, 기계 번역기나 단순 키워드 매칭으로는 해독하기 어려운 형태로 재구성합니다.
3. **모바일 최적화**: 변환 결과 영역을 클릭하거나 복사 버튼만 누르면 바로 클립보드에 복사되도록 구성해, 모바일 메신저나 커뮤니티에서도 별도 앱 없이 빠르게 활용할 수 있습니다.
