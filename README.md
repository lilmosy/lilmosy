<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Soyoung Cho. I read work where interpretations diverge. I model it as data. I build the system.">
</picture>

## 해석이 갈리는 업무를 읽어, 데이터로 설계하고 시스템으로 만듭니다.

전문가의 말과 글에서 암묵지를 꺼내 AI-ready 데이터로 옮기고, 사람과 시점이 달라도
판단을 일정한 기준으로 비교할 수 있게 합니다. 서강대학교에서 영미어문학과 경제학을
공부하고, HAICoLab에서 학부 연구원으로 일합니다.

## What I've built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><img src="assets/libcowork.jpg" width="100%" alt="청구기호 후보와 근거를 보여 주고 사서 확인을 요청하는 LibCowork 화면"></a>

### LibCowork

"전수 검사는 '틀림'을 잡지만, '달라짐'을 못 잡는다."

로욜라도서관 사서와 근로장학생의 도움을 받아 청구기호를 매기는 실제 업무 흐름을
시스템에 옮겼습니다. 확실한 책은 답 하나로, 해석이 갈리는 책은 후보와 근거를
붙입니다. 어느 쪽이든 번호를 확정하는 사람은 사서입니다.

2026 서강대 생성형 AI 아이디어 공모전 우수상 (학생 4인 팀, 설계·구현 담당)

[데모](https://lilmosy.github.io/lib-cowork-demo/library_system.html) · [코드](https://github.com/lilmosy/lib-cowork)

</td>
<td width="50%" valign="top">
<img src="assets/audit.jpg" width="100%" alt="과거 지급을 월별로 다시 판정해 내부감사에 넘기는 화면">

### 내부감사, 과거 지급 재판정

지금 아는 것으로 과거를 판단해도 될까?

나중에 드러난 관계를 이유로 이미 나간 지급을 모두 감사에 넘기는 대신, 관계가 생긴
날과 회사가 알 수 있던 날을 나눠 다시 판정했습니다. 설계부터 구현까지 혼자
했습니다.

2026 AX 인재전쟁 과제 (가상 기업 데이터와 모의 회신, 화면은 제출 뒤 다시 만든 것)

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval"><img src="assets/hclt.jpg" width="100%" alt="콘텐츠의 말로 찾다가 규정의 말로 질의를 바꿔 조항을 찾는 과정"></a>

### 방송심의 규정 검색

현장의 말과 규정의 말 사이에서 적용할 조항을 찾습니다. 실제 심의 의결을 방송 전
제작안으로 다시 써서, 그 의결이 인용한 조항을 찾는지 봤습니다. 단일 정답 400건에서
첫 번째 후보가 정답인 비율은 38.25%로, 비교한 네 시스템 중 가장 높았습니다. 10개
후보 안에 든 비율은 2위와 비슷합니다(66.75%, 65.00%).

HCLT 2026 우수논문상, 제1저자

[코드·데이터](https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval)

</td>
<td width="50%" valign="top">
<a href="https://github.com/HAICoLab/media-meta-framework-2026"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/etri-dark.svg"><img src="assets/etri-light.svg" width="100%" alt="심의사례에 적힌 근거를 규정의 정확한 조항에 잇는 그림"></picture></a>

### 방송·미디어 지식자원 구조화

방송·콘텐츠사가 쓸 규정과 심의사례를, 근거를 따라갈 수 있는 하나의 구조로 옮기는
부분을 맡았습니다.

ETRI 발주, 웹 공개정보 기반 방송·미디어 콘텐츠 메타데이터 구축 자동화 및 지식자원
구조화를 위한 통합 프레임워크 개발

[코드](https://github.com/HAICoLab/media-meta-framework-2026) · [과제 소개](https://haicolab.sogang.ac.kr/projects.html)

</td>
</tr>
</table>

## How I work

에이전트보다 먼저, 업무의 순서와 판단의 이유를 AI가 읽을 수 있게 남깁니다. 무엇을
조회하고, 무엇을 근거로 판단하고, 어디서 사람에게 넘길지 정합니다.

문서로 남겨도 해석은 갈립니다. 도서관에는 분류표가 있어도 같은 책의 번호가 갈렸고,
방송에는 규정이 있어도 현장의 말로는 맞는 조항을 찾기 어려웠습니다. 그래서 어디서
왜 갈렸는지까지 데이터로 남깁니다.

## How it started

자산운용사 인턴 때 분할과 합병을 거친 회사의 재무자료를 맞췄습니다. 가장 오래
걸린 건 계산이 아니라, 예전의 그 기업이 지금의 이 기업이 맞는지, 그 사업이
이 사업이 맞는지 대조하는 일이었습니다. 처음에는
[자료를 모으는 일을 자동화했지만](https://github.com/lilmosy/ai_consultant),
무엇이 좋은 결과인지 정하지 않으면 많이 모아도 판단에 도움이 되기 어려웠습니다.
그렇게 근거를 모으는 일에서 시작해, 무엇을 근거로 볼지 정하는 일로 나아갔습니다.

## Now

규정을 어떻게 적재하고 색인해야 AI가 근거를 잘 찾는지 비교하고 있습니다.

syjunecho@gmail.com
