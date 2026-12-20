---
layout: post
title: "판뚜 결혼 — 2022. 07. 03"
date: 2022-04-15 12:00:00 +0900
category: daily
---

결혼식 때 만들었던 청첩장. 일상 한 켠에 기록으로 남겨둡니다 💌

<div class="wedding-card-embed">
  <iframe src="https://panddu.github.io/wedding-card/"
          title="판뚜 청첩장"
          loading="lazy"></iframe>
</div>

<p style="text-align:center; margin-top:12px;">
  <a href="https://panddu.github.io/wedding-card/" target="_blank" rel="noopener">→ 청첩장 전체 페이지로 열기</a>
</p>

## 직접 만든 모바일 청첩장 기록

2022년 결혼식을 준비하면서 시중 청첩장 템플릿 대신 GitHub Pages 위에 직접 HTML·CSS·JavaScript로 제작해 배포했던 모바일 청첩장입니다. 예식이 끝난 뒤에도 개발 기록이자 추억 아카이브로 블로그에 남겨두었습니다.

* **백엔드 없는 정적 호스팅**: 별도 서버 유지비 없이 `panddu/wedding-card` 저장소에서 정적 페이지로 빌드·서빙되며, 모바일 세로 화면 비율에 맞춰 터치 제스처와 스크롤 흐름을 최적화했습니다.
* **방명록 구현**: 데이터베이스를 따로 띄우지 않고 GitHub Issues 기반 위젯(Utterances)을 연동해 지인들이 남긴 축하 메시지를 정적 사이트 안에 그대로 보관할 수 있게 구성했습니다.
* **안내 편의 기능**: 예식장 지도 연동, 캘린더 일정 등록, 계좌번호 원클릭 복사 등 하객 입장에서 필요한 동선을 한 페이지에 담았습니다.
