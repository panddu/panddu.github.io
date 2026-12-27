---
layout: post
title: "AI 시대의 코드리뷰, 이제 배포 전에 코드를 안 봅니다"
date: 2026-12-27 21:25:00 +0900
category: comms
excerpt: "AI 코딩 시대에 코드리뷰를 어디까지 세세하게 해야 할지, 그리고 코드를 직접 보지 않고도 문제를 예방하는 현실적인 방법에 대한 질문과 답변입니다."
---

뚜쪽상담소에 접수된 AI 시대의 코드리뷰 방식과 코드 확인 범위에 대한 질문과 답변입니다.

<div class="qna-report">
  <section class="qna-card">
    <ul class="qna-card__qs">
      <li class="qna-q" id="qna-zakelstorm" data-cat="dev">
        <div class="qna-q__head">
          <div class="qna-q__head-main">
            <span class="qna-q__num">188</span>
            <span class="qna-q__nick">zakelstorm</span>
            <span class="qna-q__cat qna-q__cat--dev">개발자/커리어</span>
          </div>
          <div class="qna-q__head-meta">
            <span class="qna-q__mbti">INTJ</span>
            <span class="qna-q__sep">·</span>
            <span class="qna-q__date">2026.12.27</span>
          </div>
        </div>
        <div class="qna-q__text">
          안녕하세요 판교뚜벅초 유튭를 열심히 보고있는 개발자입니다.<br>코드리뷰 관련해서 궁금한게 있는데요<br>최근 AI관련해서 코드리뷰를 어떻게 진행하는지가 사람마다 회사마다 많이 다른것같습니다.<br>어떤사람들은 구현한 함수의 interface만 보고 세부 구현은 안본다는 사람도 있고<br>어떤 사람은 아예 코드를 안본다는 사람도 있습니다.<br>저같은 경우에는 세부구현을 알아야 서비스에서 어떤 문제가 발생했을때 바로 해당 코드를 찾아가 고칠수 있다고 생각하여 결국 한줄한줄 다봐야한다고 생각합니다.<br><br>그런데 뚜벅쵸님 유튜브영상을 보니 코드를 안봤으면 큰일날뻔 한 경험을 했다고 하셨는데요<br>이 경험으로 인해 코드리뷰를 어느정도 세세하게 하고 계신지가 궁금합니다.<br>그리고 이 이후에 이런 문제가 발생하지 않게 어떻게 대처하고 계신지도 궁금합니다.<br><br>감사합니다.
        </div>
        <div class="qna-q__answer">
          <span class="qna-q__alabel">📝 답변</span>
          <span class="qna-q__date">2026.12.27</span>
          <div class="qna-q__atext">
            안녕하세요 😄 영상 열심히 봐주신다니 감사합니다 🙏<br><br>아마 <a href="https://youtu.be/El5DKRb2h7U" target="_blank" rel="noopener noreferrer">이 영상</a> 보고 주신 질문 같은데요. 사실... 그때 영상을 올렸을 때랑 지금이랑은 또 많이 다릅니다. 기술 발전이랑 사용 패턴이 워낙 빠르게 변하다 보니 어쩔 수 없는 거 같아요.<br><br>질문 주신 분처럼 장애나 이슈가 터졌을 때 바로 찾아서 고치려면 세부 구현을 알아야 하지 않나, 그 마음 저도 충분히 공감하는데요. 2026년 12월 말 현 시점에서 저희 쪽 얘기를 솔직하게 말씀드리면... 이제는 배포하기 전에 사람이 코드리뷰를 안 합니다.<br><br>안 하되, 모델한테 리뷰를 엄청 빡세게 시키는 편이에요. 저희 도메인 지식이나 성능 면에서 조심해야 할 것들을 코드리뷰 지침에 다 잘 박아놔서 그거 위주로 빡세게 돌리고요. PR이 올라가면 아예 다른 모델이 코드리뷰를 또 합니다.<br><br>이렇게 두 개의 봇이 핑퐁치면서 코드를 계속 수정해 나가고, 개발자는 그 과정에서 나오는 질문들에 답변을 해가며 방향을 잡는 편입니다. 솔직히 그렇게까지 해서도 못 잡는 이슈가 만약에 있다면... 그건 사람이 코드리뷰를 했어도 어차피 못 잡았을 거라는 생각이에요.<br><br>물론 사후에 문제가 발생했을 때 코드를 보는 케이스가 아예 없지는 않은데요. 그것도 예전처럼 쌩코드를 처음부터 쭉 뜯어보기보다는, 모델한테 먼저 이슈 분석을 시키고 나서 정확히 문제가 되는 지점에 대해서 코드를 봅니다.<br><br>그래서 결론만 말씀드리면 2026년 12월 말 현 시점에선... 저는 코드를 보지 않습니다. 아, 물론 몇 달 뒤에 기술이랑 패턴이 또 바뀌면 제 말도 바뀔 수 있습니다 😄<br><br>어디까지나 저희 쪽에서 맞춰가고 있는 방식일 뿐이라 정답은 아니지만, 조금이나마 참고가 되셨으면 좋겠습니다. 화이팅입니다!
          </div>
        </div>
      </li>
    </ul>
  </section>
</div>

<div class="video-container" style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; max-width: 100%; margin: 24px 0; border-radius: 8px;">
  <iframe src="https://www.youtube.com/embed/El5DKRb2h7U" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: none;"></iframe>
</div>
