작성 모델: Haiku / 작성일: 2026-12-15 / 입력 문서: GUIDELINES.md v0.4

# R10. UGC·익명 커뮤니티 규제 조사

> 범위: 공개 일기(사용자 생성 콘텐츠, UGC)를 익명으로 다른 사용자가 읽는 기능 (v0.4 "일기 공개 선택"). 한국 출시, 전체 연령.
> 중복 회피: R6(아동 개인정보·Families·연령 등급 기본), R7(Apple 1.4.1·5.1 민감 데이터, Google Health 선언, 계정 삭제)은 여기서 다시 정리하지 않고 UGC 관점에서만 참조한다.
>
> **법률 자문 아님.** 이 문서는 자료 조사 결과이며 법적 판단이 아니다. 실제 출시 전 법무 검토(정보통신망법 적용 대상 여부 포함)가 필요하다.

---

## 0. 조사 방법과 접근 한계 (먼저 읽을 것)

- **직접 열람 성공**: Apple App Review Guidelines 원문 (`https://developer.apple.com/app-store/review/guidelines/`, 1.2·1.1.6·4.7·5.1.1 확인). Google Play 개발자 정책 허브 (`https://developer.android.com/distribute/play-policies`, 정책 일정표만 확인, UGC 본문 없음).
- **접속 불가**: `support.google.com` (Google Play UGC·Sensitive Content·Families 원문), `www.law.go.kr` (정보통신망법·자살예방법·통신비밀보호법·전기통신사업법 원문). 이 두 도메인은 세션 네트워크에서 해석되지 않았다. 아래 Google·국내 법령 내용은 **검색 결과 요약 및 2차 기사에 의존**하며, 원문 확인 전까지 "검색 요약(미검증)"으로 표기한다.
- **사실 / 의견 구분**: "사실"은 출처 원문 또는 출처에 명시된 내용, "의견"은 이 문서 작성자(조사 모델)의 해석이다. "미확인"은 찾지 못했거나 확인 불가한 내용이다.

---

## 1. Apple App Store 규제

### 1-1. Guideline 1.2 (User-Generated Content) — 원문 (직접 확인)

출처: https://developer.apple.com/app-store/review/guidelines/ (2026-12-15 조회)

> "Apps that enable users to create, generate, upload, share, or otherwise contribute content present particular challenges, including intellectual property infringement, nonconsensual intimate imagery, and anonymous bullying. ... To prevent abuse, such apps must include:
> - A method for filtering objectionable material from being posted to the app
> - A mechanism to report offensive content and timely responses to concerns
> - The ability to block abusive users from the service
> - Published contact information so users can easily reach you"

2문단 원문 (사실, 직접 확인):

> "Apps with user-generated content or services that end up being used primarily for pornographic content, Chatroulette-style experiences, random or anonymous chat, objectification of real people (such as 'hot-or-not' voting), making physical threats, or bullying do not belong on the App Store and may be removed without notice."

> "It is your responsibility to remove content that violates this guideline, your terms of service, or your community standards. ... Egregious or repeated behavior is grounds for immediate removal..."

**사실에서 나오는 필수 요건 4개**: ① 게시물 필터링 방법 ② 신고 메커니즘 + 적시 응답 ③ 악성 사용자 차단 기능 ④ 연락처 공개.

**의견 (설계 해석)**:
- "익명 채팅(random or anonymous chat)"은 금지 유형으로 명시되어 있다. 이 앱의 공개 일기 **열람**은 1:1 채팅이 아니므로 직접 해당하지 않는다고 보는 것이 자연스럽다. 다만 **MVP에 1:1 대화·익명 쪽지를 넣으면 이 조항의 정면 대상이 된다.** → 출시 범위에서 1:1 대화 제외를 명시 결정할 것 (GUIDELINES 6장 B안 "댓글 없음"과 일치).
- "익명 괴롭힘(anonymous bullying)"이 1.2 도입부에 직접 언급된다. 익명성 자체가 문제 요소로 취급되므로, 익명이라는 사실만으로 면제되지 않는다.
- ③ "악성 사용자 차단"은 계정 개념이 약한 익명 구조에서 **"작성자 차단(해당 작성자의 일기 전체 숨기기)"** 으로 구현하는 것이 현실적이라는 것이 의견이다. 기기 기반 익명 ID(GUIDELINES 결정 A)와 맞물린다. 차단 시 기기 ID 기반 숨김이 우회될 수 있으므로 재발 방지 장치 설계가 필요하다 (의견).
- ④ "연락처 공개"는 앱 내부와 스토어 메타데이터 양쪽에 두는 것이 안전하다는 것이 의견이다. 포럼 사례에서 Apple이 앱 내 연락처 제공을 요구한 사례가 있었다 (비공식, 아래 1-4 참고).

### 1-2. Guideline 4.7.1 / 1.2.1 — 적용 여부

- 4.7은 HTML5·미니앱·챗봇 등 제3자 소프트웨어에 대한 규정이다. 이 앱의 AI(비슷한 일기 찾기·검수)는 **자체 기능**이므로 4.7 직접 적용 대상이 아니다 (의견). 다만 AI 기능이 대화형 답변을 생성하면 (GUIDELINES 2-6은 금지) 4.7 검토 대상이 될 수 있다.
- 1.2.1 Creator Content는 "크리에이터 커뮤니티"용이므로 이 앱에 해당하지 않는다 (의견).
- 출처: https://developer.apple.com/app-store/review/guidelines/ (4.7.1, 1.2.1 원문 확인)

### 1-3. Guideline 5.1.1(ii) — 익명 데이터도 동의 필요 (직접 확인, 설계 영향 큼)

> "Apps that collect user or usage data must secure user consent for the collection, even if such data is considered to be anonymous at the time of or immediately following collection."

출처: 위와 같음.

**의견**: 공개 일기를 AI 검수·매칭에 쓰거나 사용 통계를 모을 때 "익명이니 동의 없이 가능"이라는 논리가 Apple 기준에서 통하지 않는다. 익명 처리 여부와 무관하게 수집 동의 흐름이 필요하다 (GUIDELINES 2-4·2-5의 동의 흐름과 연결).

### 1-4. Guideline 4.7.5 / 1.1.6 및 연령 등급 — 확인 범위

- 1.1.6: "anonymous or prank phone calls or SMS/MMS" 금지 — 전화·문자 기능이 없으면 무관 (사실).
- **연령 등급 설문 (검색 요약, 미검증)**: 2025년 7월 발표된 새 등급 체계로 13+, 16+, 18+ 등급이 도입되었고 12+·17+는 폐지되었다. 모든 개발자는 추가 설문(앱 내 통제, 기능, 의료·웰니스 주제, 폭력 주제 등)에 답해야 하며 마감은 2026-01-31로 안내되었다 (출처: https://developer.apple.com/news/?id=ks775ehf, https://www.macrumors.com/2025/07/25/apple-overhauls-app-store-age-ratings/).
  - 이미 마감이 지났으므로 **설문 응답이 완료되었는지 확인**이 필요하다 (사실: 마감 안내 기준).
  - 설문 항목 중 "사용자 생성 콘텐츠 / 제한 없는 웹 접근" 질문 존재 여부는 **미확인** (검색으로 확인 실패).
  - 의견: 공개 일기 열람이 있으면 UGC 항목에서 "예"로 답하고, 전체 연령 목표와 충돌하지 않도록 등급을 상향(예: 16+ 또는 "더 높은 최소 연령" 설정)하는 것을 검토할 가치가 있다. Apple 안내에 따르면 정책상 최소 연령을 높게 설정하는 옵션이 있다 (사실, 출처 동일).

### 1-5. Apple 관련 미확인 항목

- 1.2 "timely responses"의 구체 기한 (시간 단위 등): 미확인. Apple은 기한을 명시하지 않는다 (사실, 원문에 숫자 없음).
- 신고 후 "필터링" 방식이 자동 검열 필수인지 여부: 미확인 (원문은 "method"만 요구).

출처(비공식 참고): https://developer.apple.com/forums/thread/807358 , https://developer.apple.com/forums/thread/749441 , https://developer.apple.com/forums/thread/133386 — 개발자 포럼 사례로, 차단 기능 요구·연락처 앱 내 표시 요구 사례가 보고되어 있다. **공식 입장이 아니므로 참고만 한다.**

---

## 2. Google Play UGC 정책

> 주의: `support.google.com` 접속 불가. 아래는 **검색 결과 요약(미검증)** 기반이다.

### 2-1. UGC 기본 요건 (검색 요약)

출처(검색 결과 URL): https://support.google.com/googleplay/android-developer/answer/12923286 , https://support.google.com/googleplay/android-developer/answer/9876937 (본문 미확인)

- **신고·차단**: 공개적으로 접근 가능한 UGC가 있는 앱은 **앱 내에서** 콘텐츠 신고와 사용자 차단 기능을 제공해야 한다 (검색 요약, 미검증).
- **기능 명칭**: 특정 라벨("신고하기" 버튼)이 필수라는 조항은 확인되지 않았다. 한 개발자 사례(Discourse 포럼)에서 뮤트/무시 기능이 차단 기능으로 인정되었다는 보고가 있으나 **개인 사례이며 공식 규정 아님 (미확인)**.
- **이용약관 동의**: UGC 생성 전 이용약관(Terms of Use) 동의를 받아야 하며, 약관은 개인정보처리방침과 **별도 문서**여야 한다 (검색 요약, 미검증).
- **선정적 콘텐츠(incidental sexual content)**: 기본 숨김 + 미성년자 제한 조건 하에서만 허용 (검색 요약).
- **처벌 금지 콘텐츠**: 불법 콘텐츠, 아동 위험 콘텐츠는 항상 금지 (검색 요약).
- **응답 기한·SLA**: 확인되지 않음 (미확인).

### 2-2. 자해·자살 콘텐츠 (Sensitive Content)

- 자해·자살·섭식장애를 **조장(promote)하는** 앱은 금지 대상 예시로 명시되어 있다 (검색 요약, 출처: https://support.google.com/googleplay/android-developer/answer/17190352 — 원문 미확인).
- 실제 집행 사례: 게임 Doki Doki Literature Club이 자해·자살 묘사 문제로 Play에서 삭제된 보도 (출처: https://www.androidauthority.com/doki-doki-literature-club-removed-from-play-store-3656582). 사실 여부는 기사 기준.
- **"정신건강 앱은 위기 상담 번호를 반드시 넣어야 한다"는 Google 요구는 검색에서 찾지 못함 (미확인 — 원문 전문 미확인)**. 이는 R7 2-3과 동일 결론이다.
- **의견**: 공개 일기 중 자해·자살 "방법" 묘사는 Google 정책에 저촉될 위험이 있으므로 GUIDELINES 2-1·2-7의 "위험 공개 일기 제외 + 위기 안내" 설계가 정책 위반 예방에도 필요하다.

### 2-3. Health apps 선언과 UGC의 교차 (R7 참조)

- Play Console Health apps 선언에 "Mental and Behavioral Health" 범주가 있다 (검색 요약, R7 2-1과 동일 출처 계열). 앱이 "정신건강" 기능을 표방하면 선언 대상이 된다. GUIDELINES 1-1 표현 원칙(치료·우울 등 금지)이 이 선언 판단에도 유리하다 (의견).

### 2-4. Families 정책과 UGC (R6 3-2 참조)

- 아동 대상 앱이면 Families 정책이 적용되고, 전체 연령 목표라도 **아동이 주 사용자가 될 수 있으면** 검토가 필요하다. UGC 노출 범위와 아동 접근은 직접 연결된다 (의견).
- Families 정책 원문 및 UGC 관련 세부 조항: **미확인** (접속 불가).

---

## 3. 한국 정보통신망법·관련 법령

> 주의: `www.law.go.kr` 접속 불가. 아래 조문 내용은 **검색 결과의 기사·해설 요약**에 근거하며, 조문 번호와 현행 여부는 law.go.kr에서 재확인이 필요하다.

### 3-1. 게시판 운영자 의무 — 삭제 요청과 임시조치 (제44조의2)

검색 요약 (사실 — 2차 자료 기준, 원문 미확인):
- 권리 침해(사생활 침해, 명예훼손 등)를 받은 사람은 운영자에게 삭제 또는 반박 내용 게재를 요청할 수 있다 (제1항).
- 운영자는 요청을 받으면 **지체 없이** 삭제·임시조치 등 필요한 조치를 하고, 신청인과 게시자에게 **즉시** 알려야 한다. 조치 사실은 게시판에 공시하는 등 이용자가 알 수 있게 해야 한다 (제2항).
- 권리 침해 여부 판단이 어렵거나 당사자 간 다툼이 예상되면 **임시조치**로 접근을 차단할 수 있으며, 기간은 **30일 이내**다 (제4항). 게시자는 재게시를 청구할 수 있다.
- 제2항에 따라 조치하면 배상책임이 감경·면제될 수 있다 (제6항).
- 임의의 임시조치(제44조의3): 운영자가 스스로 권리 침해를 인정하면 요청 없이도 조치 가능.

출처:
- https://www.law.go.kr/LSW//detcInfoP.do?detcSeq=19778 (검색 결과 링크, 본문 미확인)
- https://www.kiso.or.kr/wp-content/uploads/2021/03/210330-KISO-토론회-자료집-1.pdf (검색 결과 링크)
- https://www.lawtalk.co.kr/posts/164921 (2026 개정 관련 해설, 검색 결과 링크)

**의견 (이 앱 적용)**:
- 공개 일기는 "타인 명예훼손·사생활 노출" 신고 대상이 될 수 있다. 신고 접수 → 임시조치 → 게시자·신고자 통지 → 재게시 청구 흐름을 **신고 처리 프로세스에 그대로 반영**하는 것이 안전하다.
- "지체 없이"·"즉시 알림"을 실제 운영하려면 **신고 큐와 담당자 알림 체계**가 출시 시점에 필요하다.

### 3-2. 위헌 여부와 본인확인제 현황

- **2010헌마88 (2012.5.31)**: 임시조치 관련 조항(제44조의2 제2항 등)은 과잉금지원칙 위반이 아니라고 판단, 청구 기각 (검색 요약).
- **2010헌마47 (2012.8.23)**: 게시판 **본인확인제(제44조의5 제1항 제2호 및 시행령 조항)에 대해 위헌 결정** (재판관 전원 일치, 과잉금지원칙 위반 — 표현의 자유·개인정보자기결정권 침해) (검색 요약, 출처: https://www.lawtimes.co.kr/news/articleViewAmp.html?idxno=223846 등 — 위 요약은 검색 결과 기반).
- 2016헌마275 등 이후 사건 관련 언급이 검색 결과에 있으나 결정 내용의 세부 (정족수·주문)는 **미확인**.
- **2026년 현재 본인확인제의 법적 지위**: 미확인. 검색 결과 2026년 기사는 2026.7.7 시행 개정 정보통신망법(제44조의7 제1항 제2호의2 허위·불법정보 조항 등)을 다루며, 본인확인제 자체의 현행 상태는 확인되지 않았다.
- **의견**: 위헌 결정 이후 게시판 본인확인을 **일반적으로 강제하는 구조는 아닌 것으로 보이나** (미확인 — 조문 현행 확인 필요), 이 앱은 **기기 기반 익명 계정**(결정 A)을 유지하면서 본인확인을 도입하지 않는 방향이 법적 리스크를 낮추는 쪽이라고 본다. 단, 청소년 보호 측면에서 연령 확인은 별도 문제다 (R6, 아래 3-3).

### 3-3. 청소년보호책임자 지정 요건 (정보통신망법 제42조의3 / 시행령 제25조)

검색 요약 (미검증, 뉴스 기반):
- 전년도 말 기준 직전 3개월 일일평균 이용자 **10만 명 이상**이면 청소년보호책임자 지정 의무 사업자가 된다 (시행령 제25조, 검색 요약).
- 2018년 기사에 따르면 법 조항은 "일일평균 이용자 10만 명 이상 **또는 매출액 10억 원 이상**"인 사업자가 청소년유해매체물을 제공·매개하는 경우 지정하도록 소개되어 있다. **현행 법령 기준으로 이 매출액 요건이 유지되는지 미확인.**
- 2024년 방송통신위원회가 텔레그램을 지정 의무 사업자로 보고 자료 제출을 요청한 사례가 보도되었다 (출처: https://mobile.newsis.com/view/NISX20241107_0002950324 — 검색 요약).
- 책임자의 역할은 청소년유해정보 접근 제한·관리 조치 중심이다 (검색 요약 — 인터넷신문 조항 해설 인용, 본 앱 대상 조항과 동일한지 미확인).

**의견**: 출시 초기에는 10만 명 미만일 가능성이 높으나, 사용자가 늘면 지정 의무가 생길 수 있다. **사용자 수 모니터링 지표를 출시 시점부터 두고**, 청소년 열람 범위(GUIDELINES 6장 결정 E)를 확정할 때 이 기준을 함께 본다.

### 3-4. 불법촬영물 등 유통방지 의무

검색 요약 (미검증):
- 불법촬영물 유통방지 기술·관리 조치 의무 대상은 주로 **웹하드사업자 및 일정 규모 이상의 부가통신사업자 (사전조치의무사업자)** 이다 (출처: 방송통신위원회 자료 요약 — https://www.lawtimes.co.kr/news/articleView.html?idxno=215607 등 계열 기사).
- 책임자 지정·법정 교육 의무가 있으며, 근거는 전기통신사업법 제22조의5 제2항 및 시행령 제30조의6 제3항으로 소개되었다. 기준 고시는 방송미디어통신위원회 고시 제2026-11호 (2026-05-18 개정)로 안내되었다 (검색 요약, 미검증).
- 정보통신망법 목차에는 제44조의5(게시판 이용자의 본인 확인)·제44조의9(불법촬영물등 유통방지 책임자)가 있으나 본문은 미확인.

**의견**: 이 앱이 사전조치의무사업자에 해당하는지는 **서비스 유형·규모 기준으로 법무 확인 필요 (미확인)**. 그러나 **공개 일기에 사진·영상을 허용하지 않는 MVP 설계**는 이 의무를 크게 줄인다. 텍스트 전용 공개 일기를 권장한다.

### 3-5. 설계 시사점 요약 (정보통신망법)

- 공개 일기 신고 → 임시조치(최대 30일) → 게시자·신고자 통지 → 재게시 청구 흐름을 DB 상태값으로 구현.
- 조치 내역의 **공시** (예: 신고로 가려진 일기 수 등 집계 공개) 방식은 법 원문 확인 후 결정.
- 사진·영상 업로드 제외 (MVP).

---

## 4. 자살예방법 — 자살유발정보 유통 금지와 플랫폼 의무

### 4-1. 제19조 (자살유발정보 유통 금지) — 검색 요약 (원문 미확인)

- 정보통신망을 통한 **자살유발정보 유통 금지** 조항으로, 2019년 7월 16일부터 시행되었다 (출처: https://www.segye.com/investigative/suicide-prevention 등 검색 요약).
- 위반 시 2년 이하 징역 또는 2,000만 원 이하 벌금 (제25조 제3항 — 검색 요약). 이 조항은 자살 방법 또는 동반자살 모집 게시물 등을 유포한 행위가 대상이다.
- 2021년 신설된 **제19조의5**: 보건복지부 장관이 자살유발정보를 모니터링하고, 작성자 식별·차단·삭제 요청·긴급구조 및 수사기관 연계를 할 수 있도록 함 (검색 요약).

### 4-2. 시행령 개정 — 플랫폼 즉시 삭제·차단 의무 (입법예고 단계 기사)

검색 요약 (미검증):
- 보건복지부 시행령 일부 개정안 입법예고: 포털·SNS 등 정보통신서비스 제공자는 자살유발정보를 발견하면 **즉시 삭제·차단**하고 검색·송수신을 제한해야 하며, 조치 결과를 매월 정리해 다음 달 말일까지 장관에게 제출해야 한다.
- 기사 기준 시행 목표일 2026-11-12 (출처: https://www.segye.com/newsView/20260511514729 , https://www.mt.co.kr/society/2026/06/17/2026061511101021570 등 검색 결과).
- **오늘(2026-12-15) 기준 시행 여부는 미확인.** 시행 목표일이 지났으므로 최종 확정 여부를 law.go.kr에서 반드시 확인해야 한다.
- 집행 실적 보도(검색 요약): 2025년 자살·유해정보 신고 60만 건 중 약 17만 6천 건 삭제 (약 29%), 제19조 1항 위반 유죄 선고는 2024년 3월이 처음 (출처: https://www.segye.com/newsView/20260514519362 계열 — 미검증).

### 4-3. 설계 시사점

- **"자살 방법·동반자살 모집"성 공개 일기는 자동 차단 + 즉시 사람 검토** 경로가 필요하다. 정책상 "즉시"가 요구될 수 있으므로 AI 검수 결과를 기다리는 동안 노출하지 않는 **보류(hold) 기본값**을 검토할 것 (의견, GUIDELINES 2-1-3과 연결).
- 자살 관련 신고 건은 일반 신고보다 **우선 큐**에 둔다 (GUIDELINES 2-7 "신고된 위기 일기 우선 처리"와 일치).
- **월별 조치 결과 보고 의무**가 시행령으로 확정되면 조치 로그를 **집계 가능한 형태**로 남겨야 한다 (미확인 — 확정 후 재검토).
- 위기 안내 번호(109, 1388, 119 — GUIDELINES 2-1)를 공개 일기 차단 시 작성자에게도 노출하는 흐름이 필요하다 (GUIDELINES 2-1-3 일치).

---

## 5. 익명이어도 받는 수사기관 요청 — 로그와 보관

### 5-1. 통신비밀보호법 제15조의2 (협조 의무) — 검색 요약

- 전기통신사업자는 수사기관의 통신제한조치 및 **통신사실확인자료** 제공 요청에 협조해야 한다. 보관 기간 등 세부 사항은 대통령령으로 위임된다 (출처: https://ko.wikisource.org/wiki/통신비밀보호법 등 검색 결과, 원문 미확인).
- **보관 기간 수치(예: 3개월·6개월)는 검색으로 확인하지 못했다 (미확인).** 시행령 조문 확인 필요.
- 학술 자료(검색 요약)는 개인정보보호법 제21조 제3항의 보관 의무와 통신비밀보호법 제15조의2 및 시행령을 결합해 보관 근거를 설명한다 (출처: https://scholar.kyobobook.co.kr/article/detail/4010047327053 — 미검증).

**의견**: 이 법의 협조 의무가 **앱 운영자에게도 적용되는지(전기통신사업자에 해당하는지)는 미확인**이다. 일반적으로 통신사업자 규정이므로 법무 확인이 필요하다.

### 5-2. 통신자료 제공 요청 — 전기통신사업법 제83조 (헌법불합치)

검색 요약 (미검증):
- 헌법재판소 **2016헌마388 등 (2022.7.21)**: 수사기관의 통신자료 취득에 **사후 통지 절차가 없는 점**이 적법절차원칙 위반으로 헌법불합치 결정. 개선 시한 2023.12.31 (출처: https://www.lawtimes.co.kr/news/180404 등).
- 영장주의 위반은 인정되지 않았고, 과잉금지 위반도 법정의견에서는 인정되지 않았다 (이종석 재판관 별개의견만 위반 주장).
- 이후 사후통지 의무화 개정이 국회를 통과했다는 시민단체 보도가 있으나, 시행 연도와 최종 조문은 **미확인**.

### 5-3. 설계 시사점 (익명 + 수사기관 요청)

- **익명 ID와 계정 연결 키를 분리**: 공개 일기에 찍히는 익명 식별자와, 기기·운영 식별자 매핑 정보를 분리 보관하면 과잉 제공 리스크를 줄인다 (의견, GUIDELINES 2-3 "운영 목적 내부 식별자" 원칙과 일치).
- **보관 기간 정책을 처리방침에 명시**: 로그·신고 기록·임시조치 기록의 보관 기간을 정하고 처리방침에 쓴다. 보관 수치는 법 확인 후 확정 (미확인).
- **요청 대응 절차 문서화**: 영장·법원 결정·통신자료 요청을 구분하고, 응답 담당자와 기록 방식을 정한다 (의견).
- **"익명이니 기록이 없다"는 설명 금지**: 처리방침·앱 내 안내에서 익명성의 범위(실제로 어떤 로그가 남고 수사 요청에 응할 수 있는지)를 정확히 쓴다. 과장된 익명 보장은 스토어 심사와 소비자 분쟁 모두에서 문제가 될 수 있다 (의견).

---

## 6. 해외 참고 — EU DSA, 영국 OSA (간단 요약)

### 6-1. EU Digital Services Act (DSA)

검색 요약 (2차 자료, 조문 원문 미확인):
- **Article 16 (Notice and action)**: 불법 콘텐츠 신고 메커니즘을 제공해야 한다.
- **Article 17 (Statement of reasons)**: 콘텐츠 제한 시 이유 설명 의무.
- **Article 28 (온라인 아동 보호)**: 미성년자가 접근 가능한 플랫폼은 아동 보호 의무를 진다. 미성년자 데이터를 이용한 **프로파일링 기반 광고 금지** (제2항). Commission 가이드라인(2025)이 적용 범위를 넓게 본다.
- 출처: https://vu.nl/en/news/2026/minors-the-digital-services-act-and-the-limits-of-eu-online-protection , https://prighter.com/resources/laws/dsa/quick-access (검색 결과, 미검증). 원문은 EUR-Lex에서 직접 확인 필요 (미확인).

**의견 (적용 범위)**: EU 이용자에게 서비스를 제공하는 경우에 적용된다. **한국 출시 단독이면 직접 적용 대상이 아니다** (의견, 법률 자문 필요). 해외 확장 시 Article 16·17의 신고·사유 통지 구조를 국내 신고 흐름과 같은 설계로 두면 재작업이 줄어든다.

### 6-2. 영국 Online Safety Act 2023 — 아동 보호 의무

검색 요약 (Ofcom 공식 페이지 기반, 2026 자료 포함):
- 이 법에서 **"아동"은 18세 미만**이다 (출처: https://www.ofcom.org.uk/online-safety/protecting-children/protection-of-children-duties-under-the-online-safety-act).
- 사용자 간 서비스(user-to-user)에 아동이 **접근할 가능성이 있으면** 아동 위험 평가(children's risk assessment)를 하고, 유해 콘텐츠로부터 아동을 보호하는 조치를 해야 한다. Ofcom 행동강령(Codes of Practice)의 안전 조치 적용이 한 방법이다.
- Ofcom은 고효능 연령 확인(HEAA)을 쓰지 않는 대부분의 서비스가 아동 접근 가능성이 있다고 본다 (검색 요약, 같은 출처).
- 2026년 7월 연령 확인 보고서가 발표되었고, 아동 보호 집행 조사가 진행 중이다 (출처: https://www.ofcom.org.uk/online-safety/protecting-children/use-of-age-assurance-report-2026 — 요약 확인 수준).

**의견**: **전체 연령 대상 + 공개 일기 열람**이므로 영국 출시 시 아동 위험 평가가 기본 전제가 된다. 한국만 출시하는 현재 단계에서는 직접 의무 대상이 아니다.

---

## 7. 종합 — 설계 시사점

### 7-1. 사실 기반 핵심 결론

1. Apple 1.2는 **필터·신고·차단·연락처 공개 4가지를 필수**로 요구한다 (원문 확인).
2. Google Play UGC는 **앱 내 신고·차단, 약관 별도 동의**를 요구한다 (검색 요약, 미검증).
3. 한국은 **게시판 운영자의 삭제 요청·임시조치(30일)·게시자 통지 의무**가 핵심이며 (검색 요약), 자살유발정보는 **즉시 삭제·차단 의무가 시행령으로 강화**되는 중이다 (입법예고, 시행 여부 미확인).
4. 익명은 **면책 사유가 되지 않는다** — 1.2가 "anonymous bullying"을 명시하고, 법적 협조 의무도 익명과 무관하게 적용될 수 있다 (사실 + 의견).

### 7-2. 출시 시점 필수 기능 체크리스트 (MVP)

> 아래는 조사에서 도출된 **출시 전 필수(Must)** 항목이다. 법무 확인 전까지 "권장 포함" 기준이다.

**신고·차단·필터 (Apple 1.2 / Google UGC)**
- [ ] 공개 일기마다 **신고 버튼** (사유 분류: 개인정보 노출 / 괴롭힘·혐오 / 성적 내용 / 자해·자살 / 기타)
- [ ] **자해·자살 신고는 별도 우선 경로** (즉시 임시 숨김 + 우선 검토 큐)
- [ ] **작성자 차단**: 해당 작성자의 일기를 기기에서 숨기기 (익명 구조에서의 "악성 사용자 차단" 구현)
- [ ] 신고 **접수 확인 및 처리 결과 통지** 흐름 (신고자·게시자 양쪽)
- [ ] 게시 전 **자동 필터** (욕설·혐오·개인정보 패턴) + 사람 검토 경로 (AI 판정 오류 보완, GUIDELINES 2-6)
- [ ] 신고 처리 **내부 응답 기한** 정의 (Apple "timely" — 구체 수치는 미확인, 내부 목표로 설정)

**자살유발정보 (자살예방법 제19조)**
- [ ] 자살 방법·동반자살 모집성 내용 **보류(hold) 기본값**과 즉시 차단 경로
- [ ] 위기 안내(109·1388·119) 노출 — 게시 차단 시 작성자에게도 안내
- [ ] 조치 기록의 집계·보관 (월별 보고 의무 확정 시 대비, 미확인)

**정보통신망법 (게시판 운영자)**
- [ ] 삭제 요청 접수 창구 (권리 침해 신고와 별개로 "반박 게재 요청" 등 법정 요청 유형 포함 여부 법무 확인)
- [ ] 임시조치 기능: 최대 30일, 게시자 재게시 청구 경로, 신청인·게시자 **즉시 통지**, 조치 사실 **공시**
- [ ] 사진·영상 업로드 제외 (MVP) — 불법촬영물 유통방지 의무 대상 판단 리스크 축소
- [ ] 사전조치의무사업자 해당 여부 법무 확인 (미확인)

**연락처·약관·정책 (Apple 1.2 / Google UGC)**
- [ ] **연락처 공개**: 앱 내 설정 화면 + 스토어 메타데이터 (이메일 등, 구체 채널 결정 필요)
- [ ] **이용약관(Terms of Use)** 별도 문서, UGC 작성 전 동의 (개인정보처리방침과 분리)
- [ ] 이용 규칙 명시: 괴롭힘·혐오·성적 내용·개인 신상 노출 금지 (GUIDELINES 2-3)
- [ ] 공개 직전 "다른 사람이 익명으로 읽을 수 있어요" 확인 (GUIDELINES 2-4, 기존 설계)

**익명·수사기관 대응**
- [ ] 로그 보관 기간 정책 문서화 (법 수치 확정 후 — 미확인)
- [ ] 수사기관 요청 대응 절차 (영장 / 법원 결정 / 통신자료 요청 구분)
- [ ] 익명 식별자와 운영 매핑 분리 보관
- [ ] 익명성 범위 안내 문구 (과장 금지)

**스토어·연령**
- [ ] Apple 연령 등급 설문 완료 확인 (2026-01-31 마감 경과, UGC 항목 응답 상태 확인)
- [ ] 공개 일기 열람 연령 범위 결정 (GUIDELINES 결정 D·E) → 연령 자기신고 또는 확인 흐름
- [ ] 1:1 채팅·익명 쪽지 기능 **미포함** (Apple 1.2 "anonymous chat" 금지 유형 회피)
- [ ] 사용자 수 모니터링 지표 (청소년보호책임자 10만 명 기준 대비, 미확인 기준)

**데이터 동의**
- [ ] 공개 일기 AI 분석·사용 통계 수집 전 **동의 흐름** (Apple 5.1.1(ii) — 익명 데이터도 동의 필요)

### 7-3. 기타 설계 의견

- 댓글 없음 (GUIDELINES 결정 B 기본안) 은 Apple 1.2의 "anonymous chat"·"bullying" 위험과 법무 리스크를 모두 줄인다 (의견).
- 공개 일기 노출 빈도·열람 범위를 제한하는 것은 "괴롭힘 대상 지정" 위험 감소에도 도움이 된다 (의견).
- 신고 기능 없이 출시하면 Apple 1.2 위반으로 **반려 사유가 명확**하다 (사실 — 원문 필수 요건).

---

## 8. 결정 필요 사항

> ❓ 결정 필요: **신고·차단·필터를 MVP 필수 범위로 확정할지** — Apple 1.2 원문 기준 필수 요건이므로 "선택"이 아니다. 추천: 필수 확정.

> ❓ 결정 필요: **공개 일기 열람을 청소년(14~18세)에게 어떻게 제한할지** — GUIDELINES 결정 E (같은 연령대 분리) 확정 전, 연령 자기신고 방식과 Apple 연령 등급(13+/16+/18+) 선택을 함께 결정. 추천: 16+ 이상 등급 검토 후 확정.

> ❓ 결정 필요: **자살·자해 관련 공개 일기의 기본 처리 방식** — ① 자동 보류 후 사람 검토 vs ② AI 판정 즉시 차단 vs ③ 자동 차단 없이 신고 기반만. 추천: ①(보류 + 우선 검토), 시행령 확정 후 재검토.

> ❓ 결정 필요: **정보통신망법상 사업자 분류 (청소년보호책임자, 사전조치의무사업자) 해당 여부** — 법무 자문 필요. 현재 사용자 규모 기준 미해당 가능성 높음(의견), 법 원문 확인 전까지 결론 보류.

> ❓ 결정 필요: **로그 보관 기간과 수사기관 요청 대응 절차** — 통신비밀보호법 시행령 보관 기간(미확인) 확인 후 확정. 처리방침과 연결.

> ❓ 결정 필요: **신고 처리 응답 기한(SLA)** — Apple "timely"·정보통신망법 "지체 없이"의 내부 기준 정의 (추천: 자해·자살 신고는 당일 내, 일반 신고는 24시간 이내 — 의견).

> ❓ 결정 필요: **연락처 채널** (이메일 / 인앱 문의 / 둘 다) 및 **이용약관·처리방침 분리 문서화** 담당.

> ❓ 결정 필요: **해외 출시 여부** — EU(DSA)·영국(OSA) 출시 시 아동 위험 평가·Article 16·17 구조 추가 설계 필요. 한국 단독 출시면 보류.

---

## 9. 미확인 항목 목록

- Google Play UGC 원문 전체 (support.google.com 접속 불가) — 신고·차단 세부, 기한, Families 정책
- Google Play Sensitive Content 원문 (자해 정책 세부, 위기 번호 요구 여부)
- 정보통신망법 제44조의2·44조의3·44조의5·44조의9·제42조의3 현행 조문 (law.go.kr 접속 불가)
- 시행령 제25조 청소년보호책임자 기준의 현행 금액·인원 기준 (2018 기사 기준 매출 10억 원 요건 유지 여부)
- 본인확인제(제44조의5) 현행 법적 상태 — 2012 위헌 결정 후 조문 존재·효력
- 자살예방법 제19조·제19조의5·제25조 현행 원문, 시행령 개정안 최종 확정·시행 여부 (목표 2026-11-12)
- 통신비밀보호법 시행령 보관 기간 수치 (3개월·6개월 여부)
- 전기통신사업법 제83조 개정 시행 여부와 영장주의 도입 여부
- 불법촬영물 유통방지 사전조치의무사업자 기준 (고시 2026-11호 본문)
- Apple 연령 등급 설문의 UGC 관련 세부 항목
- EU DSA 원문(EUR-Lex), 영국 OSA 행동강령 세부 (직접 열람 안 함)

---

## 10. 출처 목록

**Apple (직접 확인)**
- https://developer.apple.com/app-store/review/guidelines/ — 1.2, 1.1.6, 4.7, 5.1.1(ii), 5.1.2(iii) 원문
- https://developer.apple.com/news/?id=ks775ehf — 연령 등급 개편 안내
- https://www.macrumors.com/2025/07/25/apple-overhauls-app-store-age-ratings/ — 13+/16+/18+ 개편 보도

**Apple 포럼 (비공식 참고)**
- https://developer.apple.com/forums/thread/807358
- https://developer.apple.com/forums/thread/749441
- https://developer.apple.com/forums/thread/133386

**Google (검색 요약, 원문 미확인)**
- https://support.google.com/googleplay/android-developer/answer/12923286 (UGC)
- https://support.google.com/googleplay/android-developer/answer/9876937 (UGC 관련)
- https://support.google.com/googleplay/android-developer/answer/17190352 (Sensitive Content, 자해)
- https://www.androidauthority.com/doki-doki-literature-club-removed-from-play-store-3656582 (집행 사례)
- https://developer.android.com/distribute/play-policies (정책 일정, 직접 확인)

**한국 법령·해설 (검색 요약, 원문 미확인)**
- https://www.law.go.kr/LSW//detcInfoP.do?detcSeq=19778 (정보통신망법 링크, 본문 미확인)
- https://www.kiso.or.kr/wp-content/uploads/2021/03/210330-KISO-토론회-자료집-1.pdf
- https://www.lawtalk.co.kr/posts/164921
- https://www.lawtimes.co.kr/news/articleViewAmp.html?idxno=223846 (본인확인 위헌 관련)
- https://www.lawtimes.co.kr/news/articleView.html?idxno=215607 (불법·허위조작정보 규제 해설)
- https://mobile.newsis.com/view/NISX20241107_0002950324 (청소년보호책임자, 텔레그램 사례)
- https://www.lawtimes.co.kr/news/180404 (통신자료 헌법불합치)
- https://scholar.kyobobook.co.kr/article/detail/4010047327053 (통신비밀보호법 보관 관련 해설)
- https://ko.wikisource.org/wiki/통신비밀보호법 (조문 참고, 미검증)

**자살예방 관련 (검색 요약)**
- https://www.segye.com/investigative/suicide-prevention
- https://www.segye.com/newsView/20260511514729
- https://www.mt.co.kr/society/2026/06/17/2026061511101021570
- https://www.segye.com/newsView/20260514519362
- https://www.ytn.co.kr/_ln/0103_202610101808027380

**해외**
- https://www.ofcom.org.uk/online-safety/protecting-children/protection-of-children-duties-under-the-online-safety-act
- https://www.ofcom.org.uk/online-safety/protecting-children/use-of-age-assurance-report-2026
- https://vu.nl/en/news/2026/minors-the-digital-services-act-and-the-limits-of-eu-online-protection (DSA 해설, 2차)
- https://prighter.com/resources/laws/dsa/quick-access (DSA 조문 목차, 2차)

---

*이 문서는 법률 자문이 아니다. 법적 판단이 필요한 항목은 반드시 법무 검토를 거쳐야 한다.*
