작성 모델: Haiku / 작성일: 2026-12-15 / 입력 문서: GUIDELINES.md

# R7. 앱스토어·구글플레이 심사 기준 (정신건강·웰니스 앱)

> 범위: 감정 기록 + 식물 성장 게임화 앱, 웰니스 포지셔닝, 전체 연령, AI 없음, 한국 출시 목표.
> 조사 한계: `support.google.com` 도메인이 이 세션에서 해석되지 않아 Google Play 공식 정책 페이지(Health apps 정책, Data safety, Sensitive/Self-harm 정책)는 **원문을 직접 확인하지 못했다**. Google 관련 내용은 developer.android.com 공식 페이지와 검색 스니펫에 의존하며, 해당 항목은 "미확인"으로 표시했다. 한국 법령 원문(전자상거래법, 개인정보 보호법)도 직접 열람하지 못했다.

---

## 1. Apple App Store 심사 기준

### 1-1. 건강/의료 (Guideline 1.4.1)
- 원문 요지: 의료 앱은 "진단이나 치료에 쓰일 수 있는 경우" 더 엄격히 심사된다. 건강 측정 정확도 주장은 데이터와 방법론을 공개해야 하며, 검증할 수 없으면 반려될 수 있다. 앱은 의사 상담을 권장하는 문구를 포함해야 한다.
  - 출처: https://developer.apple.com/app-store/review/guidelines/ (1.4.1, 2025~2026 시점 원문. 페이지에 "최종 수정일" 표기 없음 → 버전 확인 미확인)
- **사실**: 1.4.1은 "진단·치료에 쓰일 수 있는" 앱을 겨냥한다. 웰니스 앱이라도 "우울 완화", "치료" 같은 효능 표현이 있으면 의료 앱으로 분류될 위험이 있다.
- **의견(개발팀 판단 필요)**: GUIDELINES 1-1의 "치료 주장 금지" 원칙은 이 심사 기준과도 맞는다.

### 1-2. 민감 데이터 (Guideline 5.1.1, 5.1.2, 5.1.3)
- **5.1.1(i) 개인정보 처리방침**: 앱 내부와 App Store Connect 양쪽에 링크 필수. 수집 데이터, 사용 목적, 제3자 공유, 보관·삭제 정책, 동의 철회 및 삭제 요청 방법을 명시해야 함.
  - 출처: https://developer.apple.com/app-store/review/guidelines/
- **5.1.1(ii) 동의**: 사용자 데이터 수집 전 동의 필요. 동의 철회 방법을 쉽게 제공해야 함. 목적 문자열(purpose string)을 명확히 작성.
- **5.1.1(iii) 최소 수집**: 핵심 기능에 필요한 데이터만 요청.
- **5.1.2(i) 공유**: 제3자와 데이터를 공유할 때 명시적 동의 필요. 광고 목적 공유 제한.
- **5.1.2(iii)**: "익명화·집계" 데이터라도 사용자 프로필 재구성 시도 금지.
- **5.1.3(Health)**: HealthKit 등 건강 데이터는 광고·마케팅·데이터 마이닝 목적 사용 금지. 사용자 건강 데이터를 기기 외부 또는 iCloud에 저장하는 것 제한(5.1.3(ii) "may not store personal health information in iCloud").
  - **사실**: 이 앱의 감정 기록은 HealthKit 데이터가 아니지만, 심사관은 "건강 관련 민감 데이터"로 볼 수 있다. HealthKit 연동을 하지 않는다면 5.1.3 직접 적용은 제한적이다(해석은 의견).
- **5.1.4 Kids**: 아동 개인정보 수집 시 COPPA·GDPR 등 준수. 앱이 아동을 주 대상으로 하면 서드파티 분석·광고 SDK 제한.

### 1-3. 개인정보 라벨 (App privacy details / Privacy Nutrition Label)
- 출처: https://developer.apple.com/app-store/app-privacy-details/
- 요구: 자사 및 서드파티 SDK(분석, 광고, 크래시 리포트 등)의 수집 관행까지 포함해 App Store Connect에 답변해야 함. 신규 앱과 업데이트 모두 필수.
- 데이터 카테고리(확인됨): Health & Fitness, Sensitive Info, User Content(Other User Content 등), Identifiers, Usage Data, Diagnostics 등.
- **사실**: "기기에서만 처리되고 외부로 전송되지 않는 데이터는 '수집(collect)'으로 보지 않으며 답변할 필요가 없다." 라벨 작성 방식상, 감정 기록을 기기 내에만 둔다면 기록 데이터 자체는 수집으로 신고할 필요가 없을 수 있다. 단, 분석 SDK가 이벤트를 외부로 보내면 해당 데이터 신고 필요.
- **미확인**: "Data Not Collected" 옵션 명칭 및 정확한 UI 흐름은 이번 조사에서 원문으로 확인하지 못함.

### 1-4. 계정 삭제 (Guideline 5.1.1(v))
- 원문 요지: 앱이 계정 생성을 지원하면 **앱 내에서 계정 삭제를 시작할 수 있어야 한다**. 로그인 없이 쓰는 앱은 이 조항 적용 대상이 아님.
  - 출처: https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion
  - 출처(원문 조항): https://developer.apple.com/app-store/review/guidelines/
- 커뮤니티 해석(공식 아님, 참고용): 삭제 절차가 수동·지연되어도 되지만 소요 시간 안내와 완료 확인을 해야 함. 고객센터 이메일만으로 삭제하게 하면 반려 사유가 됨.
  - 출처(커뮤니티): https://developer.apple.com/forums/thread/681790
- **사실**: 계정 개념이 없고 기기 내 저장만 하는 MVP라면 5.1.1(v) 직접 적용 대상이 아니다. 그러나 나중에 서버 동기화·소셜 로그인·기기 간 이전을 추가하면 **앱 내 계정 삭제가 필수**가 된다.

### 1-5. 정신건강·자해 관련 조항
- Apple 공식 가이드라인 본문에서 "mental health", "self-harm" 키워드는 **찾지 못함** (가이드라인 1.3 키즈, 1.4.1, 5.1.1~5.1.4 확인). 자해 콘텐츠에 관한 별도 조항은 **미확인**.
- 대신 1.4.1(의료 주장), 5.1.x(민감 데이터), 2.3.8(메타데이터에서 아동 대상 암시 금지)이 실제 적용 조항이다.
  - 2.3.8 관련 원문 인용(5.1.4 본문 중): "Apps not in the Kids Category cannot include any terms in app name, subtitle, icon, screenshots or description that imply the main audience for the app is children." 출처: https://developer.apple.com/app-store/review/guidelines/

---

## 2. Google Play 정책

### 2-1. Health apps 정책 / Health apps declaration
- **확인된 사실 (developer.android.com 공식)**: 출시 전 Play Console의 App content 페이지에서 **Health apps 선언(Health apps declaration)** 을 작성해야 한다. 건강 기능이 없는 앱도 "My app does not have any health features" 선택 필요.
  - 출처: https://developer.android.com/health-and-fitness/health-connect/publish
- **선언 카테고리(확인됨, 위 페이지 기준)**: 
  - Health and fitness: Stress management, relaxation, mental acuity / Diseases and conditions management 등
  - Medical: **Mental and Behavioral Health** 등
  - 본 앱은 "Stress management, relaxation, mental acuity"(웰니스 쪽) 또는 "Mental and Behavioral Health"(정신건강 쪽) 중 선택 필요. 후자는 의료 쪽 심사가 강화될 가능성이 있다는 것은 **의견**.
- **검색 스니펫(원문 미확인, support.google.com/googleplay/android-developer/answer/16679511)**: 정신건강 도구(상담·중독 회복 등)는 "Mental and Behavioral Health" 범주로 선언 대상. 웰니스(명상·이완·인지 건강)도 health 영역에 포함될 수 있음. 의료 기능을 제공하면 규제 증빙 또는 면책 문구(disclaimer) 필요. 잘못되거나 해로울 수 있는 건강 기능 금지.
- **미확인**: 2025년 10월 30일 공지된 정책 변경이 웰니스 앱에 주는 구체적 영향.

### 2-2. Data safety 섹션
- **확인됨**: Data safety 섹션에 "건강 정보(Health info)" 데이터 유형이 있으며, Health Connect 사용 시 추가 선언이 필요하다.
  - 출처: https://developer.android.com/health-and-fitness/health-connect/publish
- **미확인(원문 접근 실패)**: 암호화 전송 여부 표기, 계정 삭제 URL 요구, 민감 정보 별도 표기 세부 규칙.
  - 시도 URL: `https://support.google.com/googleplay/android-developer/answer/10787469` (DNS 해석 실패)
- 개인정보 처리방침 URL: Play Console에 필수 등록. 건강 앱은 민감 데이터 처리 방식을 기술한 처리방침을 게시해야 함(검색 스니펫 기준, 원문 미확인).

### 2-3. 민감 정보 / 자해 관련 콘텐츠 정책
- **검색 스니펫(미확인 원문)**: 구글 정책은 자해·자살·섭식장애를 조장하는 콘텐츠를 금지하며, 특히 그래픽하게 묘사하면 제재 대상이 된다. 
  - 출처(스니펫 기준): https://support.google.com/googleplay/android-developer/answer/17190352 (원문 미확인)
- **조사 결과**: "정신건강 앱은 위기 상담 번호를 반드시 넣어야 한다"는 **Google 정책 요구는 찾지 못함** (확인 실패 아님, 해당 조항 부재로 보임 — 단 원문 전문 미확인).
- 실제 제재 사례: 자해 묘사로 게임이 Play에서 삭제된 보도가 있음 (https://www.androidauthority.com/doki-doki-literature-club-removed-from-play-store-3656582). 위기 번호 표시 의무는 이 기사에도 확인되지 않음.

### 2-4. 타겟 연령 / 가족
- 아동 대상 앱은 Families 정책 적용. 전체 연령을 목표로 하면 "아동 대상이 아님"과 "어린이 포함" 사이의 선택이 필요.
- **미확인**: Families 정책 원문, 아동 대상 광고 SDK 제한 세부. (GUIDELINES 2-5의 Google Families 정책 확인 항목으로 남김.)

---

## 3. 정신건강·웰니스 앱 반려 사례와 흔한 사유

> 주의: 아래는 대부분 **개발자 포럼 게시물(커뮤니티 기록)** 기반이다. 공식 심사 결정 기록이 아니므로 "사실"이 아니라 "관찰된 패턴"으로 본다.

| 흔한 사유 | 내용 | 출처 |
|---|---|---|
| 의료 주장으로 판단 (1.4.1) | 웰니스 앱인데도 "건강 측정·진단" 맥락이 보이면 1.4.1 반려. 면책 문구만 추가해서는 해결되지 않았다는 사례 다수 | https://developer.apple.com/forums/thread/807508 , https://developer.apple.com/forums/thread/772732 |
| 면책 문구만으로 부족 | 정신건강 채팅 앱이 "의료 서비스 아님" 문구를 넣고도 반복 반려 | https://developer.apple.com/forums/thread/772732 |
| 근거(출처) 누락 | 건강 관련 권고·계산에 출처가 없으면 반려 사유가 된다는 보고 | 위 동일 |
| 정확도 주장 근거 부족 | 건강 측정 정확도 주장에는 방법론 공개 필요 (1.4.1 원문) | https://developer.apple.com/app-store/review/guidelines/ |
| 수면·이완 콘텐츠 해석 | 의료 콘텐츠가 없다고 주장했지만 평가 화면·이완 기법 스크린샷으로 문의 받은 사례 | https://developer.apple.com/forums/thread/807508 (유사 사례) |
| 계정 삭제 누락 (5.1.1(v)) | 계정 생성 앱에 앱 내 삭제 없음 → 반려 | https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion |
| 민감 데이터 처리 불명확 | 개인정보 처리방침에 데이터 보관·삭제 설명 없음 | https://developer.apple.com/app-store/review/guidelines/ (5.1.1(i)) |
| 자해 묘사 (Google) | 자해 콘텐츠의 그래픽 묘사로 삭제 | https://www.androidauthority.com/doki-doki-literature-club-removed-from-play-store-3656582 |

**항소(appeal) 팁 (커뮤니티 의견)**: 반려 사유 항목별로 구체 근거를 제시하고, 반려 1건당 1회 항소. 리뷰어가 요청한 기능을 먼저 해명. 출처: https://developer.apple.com/forums/thread/807508

---

## 4. 스토어 설명 문구에서 피해야 할 표현

### 4-1. 피해야 할 표현 (1.4.1·Health 선언·의료기기 오인 위험)
- 치료·완화 효능: "우울증 치료", "우울감 완화", "마음의 병을 낫게", "치유 효과" (GUIDELINES 1-1 원칙과 동일)
- 진단·측정: "우울증 자가진단", "감정 상태 진단", "마음 건강 점수로 판정"
- 임상 근거 과장: "임상 검증", "의학적으로 입증된", "clinically proven", "과학적으로 우울을 줄입니다" (출처 없이 사용 금지 — GUIDELINES 2-4)
- 전문가 대체 암시: "상담사를 대신", "심리 상담 앱", "의사 없이도"
- 자해·위기 관련 자극적 표현

### 4-2. 권장 표현 예시 (의견)
- "오늘의 감정을 기록하고 돌아보는 마음 관리 앱"
- "감정을 적는 습관을 돕는 기록 앱"
- "전문적인 도움이 필요하다면 전문가와 상담하세요" (위기 번호 함께)

### 4-3. 아동 암시 표현 (Apple 2.3.8 / 5.1.4 원칙)
- "어린이용", "For Kids", "아이들을 위한" 등 메타데이터에 쓰면 Kids 카테고리 외에서 반려 위험. 전체 연령 대상이라도 이 용어는 피해야 함.

---

## 5. 출시 체크리스트

### 5-1. 계정·개발자 등록
- [ ] Apple Developer Program 등록 (개인 또는 법인). 의료·민감 정보 취급 앱은 법적 주체 제출을 권장(5.1.1(ix)은 "healthcare" 등 규제 분야에서 법인 제출 요구 — 본 앱이 해당하는지는 **의견/법률 검토 필요**)
- [ ] Google Play Console 개발자 계정 등록 (개인/조직 선택, 신원 확인)
- [ ] 두 스토어 모두 **한국 사업자 정보 표시** (아래 5-2)

### 5-2. 사업자 정보 표시 (한국)
- **Apple 확인됨**: 한국 소재 개발자는 App Store Connect → Business → Agreements → Compliance → Korean Law에서 **식별 정보를 입력·검증**해야 함. 전자상거래법에 따라 제품 페이지에 표시.
  - 조직: 회사명, 이메일, 전화번호, 사업자등록번호(BRN)
  - 개인: 이메일, 사업자등록번호(BRN)
  - 출처: https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-korea-compliance-information/
- **Apple 미확인**: 통신판매업 신고번호 입력 여부, 주소 표기 — 해당 페이지에 없음.
- **전자상거래법 원문 조항 미확인**: 검색에서 나온 민간 블로그는 "상호, 대표자, 주소, 연락처, 사업자등록번호, 통신판매업 신고번호, 개인정보관리책임자 등을 초기 화면에 표시"라고 정리했으나, 이는 2차 자료라 신뢰도가 낮다. 앱이 유료 판매를 하지 않는다면 통신판매업 신고 의무 적용 여부 자체가 **미확인**이다.
  - 참고 출처(2차): https://www.i-boss.co.kr/ab-1486517-4831 (민간 블로그, 참고용)
  - 공공 안내: https://www.easylaw.go.kr (전자상거래법 항목, 원문 미열람)
- 통신판매업 신고 면제 기준(직전년도 거래 50회 미만 등)은 검색 자료에 있었으나 원문 확인 못 함 → 미확인.

### 5-3. 개인정보 처리방침 (필수)
- [ ] 한국어 처리방침 URL을 App Store Connect와 Play Console에 등록 (양쪽 필수)
- [ ] 앱 내부에서도 접근 가능하도록 설정 메뉴에 링크 (5.1.1(i))
- [ ] 처리 항목: 감정 기록, 글, 기기 식별자 등, 민감정보(건강 정보) 처리 목적·보관·삭제
- [ ] 민감정보 처리 동의 항목 분리 (개인정보 보호법 제23조 취지 — 원문 미확인)
- [ ] 제3자 SDK(분석, 크래시 리포트)의 수집 항목 확인 후 Apple 라벨·Google Data safety에 반영
- [ ] 개인정보 관리책임자 연락처 명시

### 5-4. 앱 기능 관련
- [ ] 앱 내 계정 삭제 또는 "모든 데이터 삭제" 기능 (GUIDELINES 2-3 요구. 계정이 생기면 5.1.1(v) 필수)
- [ ] 위기 번호(109, 1577-0199, 119, 청소년 1388) 상시 노출 — 스토어 정책상 명시 요구는 **미확인**이나 GUIDELINES 2-1로 필수
- [ ] 의료 면책 문구 (앱 설명 및 앱 내): "치료를 대신하지 않으며 진단 도구가 아닙니다"
- [ ] 광고 SDK 미포함 (감정 데이터 보호 원칙)

### 5-5. 스토어 제출 자료
- [ ] 스크린샷·설명에서 4장 피해야 할 표현 검수
- [ ] 연령 등급(Apple 연령 등급 설문, Google IARC 설문) 응답 — 자해 관련 콘텐츠 유무 정확히 표기
- [ ] Apple 앱 카테고리 선택 (Health & Fitness vs Lifestyle) — 결정 필요
- [ ] Health apps 선언 카테고리 선택 — 결정 필요
- [ ] 리뷰어용 메모: 기기 내 저장 구조, 위기 안내 동작, 의료 주장 없음 명시

---

## 6. 설계 시사점

1. **MVP는 기기 내 저장을 기본으로 한다.** 외부 전송이 없으면 Apple 라벨에서 수집 신고 부담이 줄고(1-3), Google Data safety 작성도 단순해진다. 서버 동기화 도입 시 라벨·처리방침·계정 삭제(5.1.1(v))를 모두 다시 맞춰야 함.
2. **계정 없이 출시하는 것을 권장 (의견).** 계정 생성 시 앱 내 삭제 기능이 필수가 된다.
3. **문구는 "기록·돌아보기·마음 관리"로 통일한다.** 치료·진단·임상 표현을 쓰지 않는다. 1.4.1 반려 패턴과 가장 직접 연결된다.
4. **효능 주장에는 출처를 붙이되, 스토어 설명에는 효능을 쓰지 않는다.** 근거 문서는 앱 내 "왜 도움이 되나" 화면이나 웹 페이지에 둔다 (GUIDELINES 2-4와 일치). 단, 웹 근거를 링크해도 스토어 설명의 효능 문구는 여전히 위험하다는 점은 미확인.
5. **Health 선언은 가장 보수적인 카테고리로 시작하고, 리뷰 피드백을 보고 조정한다 (의견).** 정신건강 카테고리 선택 시 의료 쪽 심사가 강해질 가능성이 있다.
6. **위기 번호는 앱 내 상시 노출 + 자해 키워드 감지 시 안내 우선.** 스토어 심사에서 명시 요구는 확인되지 않았지만, 자해 콘텐츠 정책 위반 리스크를 줄이고 사용자 안전에 필수 (GUIDELINES 2-1과 일치).
7. **만 14세 미만 사용자를 받을 경우 Apple Kids 카테고리 여부를 결정해야 한다.** Kids 카테고리는 서드파티 분석·광고 제한이 크다. 전체 연령이라도 Kids 카테고리를 쓰지 않으면 메타데이터에 "어린이" 암시 표현을 쓰지 말아야 한다(4-3).

---

## 7. 미확인 항목 요약
- Google Play 공식 Health apps 정책 원문 및 2025년 10월 정책 변경 영향
- Google Play Data safety 세부 규칙(암호화 표기, 삭제 URL 요구)
- Google Play 자해 콘텐츠 정책 원문 및 위기 번호 요구 유무 (원문 전문 확인 필요)
- Apple 자해·정신건강 관련 직접 조항 (본문 중 해당 키워드 없음 — 전체 원문 재확인 필요)
- 전자상거래법 사업자 정보 표시 조항 원문 및 통신판매업 신고 적용 여부
- 개인정보 보호법 제23조 민감정보 처리 원문과 2026년 시행 예정 개정(민간 자료에서 2026-09-11 표기, 미확인)
- Apple 개인정보 라벨 "Data Not Collected" UI 명칭

---

## 8. 출처 목록
- Apple App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- Apple 5.1.1(v) 계정 삭제: https://developer.apple.com/help/app-review/guideline-reference/5-1-1-account-deletion
- Apple App privacy details: https://developer.apple.com/app-store/app-privacy-details/
- Apple 한국 사업자 정보: https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-korea-compliance-information/
- Google Play Health Connect 게시 가이드 (Health apps 선언 카테고리 포함): https://developer.android.com/health-and-fitness/health-connect/publish
- Google Play 정책 (검색 스니펫만, 원문 미확인): https://support.google.com/googleplay/android-developer/answer/16679511 , https://support.google.com/googleplay/android-developer/answer/17190352
- Apple 커뮤니티 반려 사례 (공식 아님): https://developer.apple.com/forums/thread/807508 , https://developer.apple.com/forums/thread/772732 , https://developer.apple.com/forums/thread/681790
- 자해 콘텐츠 삭제 보도: https://www.androidauthority.com/doki-doki-literature-club-removed-from-play-store-3656582
- 한국 전자상거래법 공공 안내(원문 미열람): https://www.easylaw.go.kr

---

> ❓ 결정 필요: 1. MVP 데이터 저장 방식 — 기기 내 전용(라벨·계정 삭제 부담 최소)으로 갈지, 서버 동기화를 포함할지.
> ❓ 결정 필요: 2. 계정 기능 도입 여부 (도입 시 앱 내 계정 삭제 기능 필수).
> ❓ 결정 필요: 3. Google Play Health apps 선언 카테고리 — "Stress management, relaxation, mental acuity"(웰니스 쪽) vs "Mental and Behavioral Health"(정신건강 쪽). 심사 리스크와 포지셔닝의 균형 판단 필요.
> ❓ 결정 필요: 4. Apple 앱 카테고리 (Health & Fitness vs Lifestyle).
> ❓ 결정 필요: 5. 사업자 형태(개인/법인)와 통신판매업 신고 필요 여부 — 유료 기능 계획 유무에 따라 달라짐. 법률 자문 권장.
> ❓ 결정 필요: 6. Kids 카테고리 사용 여부 (만 14세 미만 사용자를 받는 범위 확정 필요, GUIDELINES 2-5와 연계).
> ❓ 결정 필요: 7. 원문 확인 불가 항목(Google 정책 전문, 전자상거래법·개인정보 보호법 조문)을 재조사할지, 아니면 법률 검토 단계로 넘길지. support.google.com 접근 허용이 필요하다.
