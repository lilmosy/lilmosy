<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Soyoung Cho. Asking why before automating.">
</picture>

## 판단의 이유부터 묻고,<br>AI에 맡길 일과 사람이 볼 일을 나눕니다.

자동화하기 전에, 담당자가 무엇을 보고 판단하는지부터 묻습니다. 반복 조회와 계산은
코드에, 문서 판독은 AI에 맡기고, 판단이 갈리는 지점은 근거와 함께 사람에게 넘깁니다.
지금은 서강대학교 HAICoLab 학부 연구원으로 규정을 어떤 구조로 적재하고 색인해야
AI가 근거를 잘 찾는지 연구하고, 금융을 포함한 여러 업무의 판단과 규정으로 넓혀 가려 합니다.

`Human-AI Workflow` `Knowledge Structuring` `Evidence Retrieval`

## What I've built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://lilmosy.github.io/lib-cowork-demo/library_system.html"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-libcowork-dark.svg"><img src="assets/card-libcowork-light.svg" width="100%" alt="같은 책에 두 서가의 점수가 0.93과 0.83으로 붙어 있어, 두 후보와 근거를 사서에게 넘긴다"></picture></a>

### LibCowork

"전수 검사는 '틀림'을 잡지만, '달라짐'을 못 잡는다."

로욜라도서관 사서의 워크플로 및 근로장학생 의뢰를 기반으로 청구기호를 매기는 실제 업무 흐름을
시스템에 옮겼습니다. 확실한 책은 답 하나로, 해석이 갈리는 책은 후보와 근거를
붙입니다. 어느 쪽이든 번호를 확정하는 사람은 사서입니다.

2026 서강대학교 생성형 AI 아이디어 공모전 우수상          
(250개 이상 팀 중 3위 · 5인 팀 · PoC 설계 및 구현 리드)

[데모](https://lilmosy.github.io/lib-cowork-demo/library_system.html) · [코드](https://github.com/HAICoLab/sogang_renAIssance)

</td>
<td width="50%" valign="top">
<a href="https://github.com/lilmosy/internal-audit-timeline"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-audit-dark.svg"><img src="assets/card-audit-light.svg" width="100%" alt="지급 21건을 지금 아는 것, 그때 알 수 있던 것, 소명을 받은 뒤로 나눠 다시 판정한다"></picture></a>

### 내부감사, 과거 지급 재판정

"나중에 안 사실로, 그때의 지급을 판단할 수는 없다."

나중에 드러난 관계를 이유로 이미 나간 지급을 모두 감사에 넘기는 대신, 관계가 생긴
날과 회사가 알 수 있던 날을 나눠 다시 판정했습니다. 

2026 AX 인재전쟁 과제 2916명 중 상위 10% 

[데모 (공모전 제출본)](https://w07-rebate-controldeck-7cnp.axhub.app) · [코드](https://github.com/lilmosy/internal-audit-timeline)

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-hclt-dark.svg"><img src="assets/card-hclt-light.svg" width="100%" alt="현장의 말로는 찾지 못한 조항을 규정의 말로 바꿔 찾는다"></picture></a>

### 방송심의 규정 검색

"제작진은 장면을 말하고, 규정은 개념을 말한다."

현장의 말과 규정의 말 사이에서 적용할 조항을 찾습니다. 실제 심의 의결을 방송 전
제작안으로 다시 써서, 그 의결이 인용한 조항을 찾는지 봤습니다. 단일 정답 400건에서
상위 10개 후보 안 정답률 66.75%로, 비교한 네 방식 중 가장 높았습니다. 

HCLT 2026 우수논문상, 제1저자     
ACL under review  

[코드·데이터](https://github.com/lilmosy/hclt2026-broadcast-regulatory-retrieval)

</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-etri-dark.svg"><img src="assets/card-etri-light.svg" width="100%" alt="여러 출처의 같은 작품은 공통 양식 하나로, 심의사례의 근거는 규정의 정확한 조항으로 잇는다"></picture>

### 방송·미디어 지식자원 구조화

"같은 작품이 출처마다 다르고, 사례의 근거는 원문과 끊겨 있다."

방송·콘텐츠사가 쓸 규정과 심의사례를, 근거를 따라갈 수 있는 하나의 구조로 옮기는
부분을 맡았습니다. 작품 메타데이터는 4개사 공통 양식과 같은 작품을 판별하는 규칙을
설계했습니다.

ETRI 발주        
4개 방송·콘텐츠사 활용 대상      
웹 공개정보 기반 방송·미디어 콘텐츠 메타데이터 구축 자동화 및 지식자원 구조화를 위한 통합 프레임워크 개발

(계약상 코드 비공개) · [과제 소개](https://haicolab.sogang.ac.kr/projects.html)

</td>
</tr>
</table>

## How it started

자산운용사 인턴 때 분할과 합병을 거친 회사의 재무자료를 맞췄습니다. 가장 오래
걸린 건 계산이 아니라, 예전의 그 기업이 지금의 이 기업이 맞는지, 그 사업이
이 사업이 맞는지 대조하는 일이었습니다. 처음에는
[자료를 모으는 일을 자동화했지만](https://github.com/lilmosy/ai_consultant),
누가 어떤 결정에 쓸지 정하지 않으니 아무도 쓰지 않았습니다.
그렇게 자료를 모으는 일에서 시작해, AI와 사람의 일을 나누는 일로 나아갔습니다.

syjunecho@gmail.com
