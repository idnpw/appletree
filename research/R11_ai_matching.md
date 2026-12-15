작성 모델: Haiku / 작성일: 2026-12-15 / 입력 문서: GUIDELINES.md v0.4

# R11. AI 매칭·검수 기술과 개인정보

> 범례: **[사실]** = 출처 URL로 확인한 내용 / **[의견]** = 조사자의 판단 / **미확인** = 이번 조사에서 확인하지 못함
> 가격은 조사 시점(2026-12-15) 기준 표기. 공식 페이지를 직접 열지 못한 가격은 제3자 자료임을 표시.
> 접속 실패: `developers.openai.com`, `docs.voyageai.com` (DNS 해석 실패, 세션 네트워크 허용 목록 문제로 보임). 해당 사이트 가격은 검색 결과 스니펫 기준이며 **미검증**.

---

## 1. 한국어 텍스트 임베딩 모델

| 모델 | 구분 | 한국어 성능 근거 | 가격 (1M 토큰) | 자체 호스팅 |
|---|---|---|---|---|
| OpenAI text-embedding-3-small | 상용 API | 한국어 전용 벤치 미확인 | $0.02 (배치 약 $0.01, 제3자 기준) [사실·스니펫] https://developers.openai.com/api/docs/models/text-embedding-3-small (검색 스니펫, 직접 열기 실패) | 불가 |
| Voyage voyage-3 / voyage-multilingual-2 | 상용 API | "범용·다국어 검색 품질" 포지셔닝 [사실·제3자 문서 인용] https://docs.pinecone.io/models/voyage-3 ; 한국어 벤치 미확인 | voyage-3 $0.06, voyage-multilingual-2 $0.12 (제3자 집계 및 스니펫, 2026 기준 미확인) https://docs.voyageai.com/docs/pricing (직접 열기 실패) | 불가 |
| Upstage Embedding (Solar Embedding Large 등) | 상용 API (국내) | AWS Marketplace 설명상 영/한/일 등 다국어 검색 최적화 [사실] https://aws.amazon.com/marketplace/pp/prodview-dldbdmws5l52i | 제3자 추적 기준 Embed 2 $0.10 → $0.02 (2026-07 스냅샷), 무료 체험 연장 기간 있음. 현재 가격 **미확인** https://pricingsaas.com/companies/upstage | 불가 |
| Naver (HyperCLOVA X 임베딩) | 상용 API (국내) | — | **미확인** (검색 결과 없음) | 불가 |
| BGE-M3 | 오픈소스 | 다국어 검색 모델로 한국어 포함 [의견·일반지식] | 해당 없음 | 가능 (1024차원, 대형 모델이라 CPU/소형 GPU 배치 처리 필요 — 용량·속도는 **미확인**) |
| KURE-v1 (BGE-M3 한국어 파인튜닝) | 오픈소스 | 저자 자체 보고 성능 우위. 독립 검증 **미확인** [사실] https://huggingface.co/nlpai-lab/KURE-v1 | 해당 없음 | 가능 |
| multilingual-e5-small / large | 오픈소스 | 한국어 포함 다국어. 소형 모델은 온디바이스 후보 [사실] 커뮤니티 ONNX/CoreML 변환 다수 https://huggingface.co/nixiesearch/multilingual-e5-small-onnx | 해당 없음 | 가능 (소형은 모바일 가능) |
| KoSimCSE | 오픈소스 | 2025 이후 비교 자료 **미확인** | 해당 없음 | 가능 |

**1,000건당 임베딩 비용 (일기 1건 ≈ 500토큰 가정 — 한국어 토큰 수는 미측정, 가정)**
- OpenAI text-embedding-3-small: 약 $0.01
- Voyage-3: 약 $0.03
- Upstage Embed 2: 약 $0.01 (제3자 추적 기준, 미확인)
- 자체 호스팅: API 비용 0, 서버 비용만 발생

**[의견]** 임베딩 API 비용은 이 규모에서 무시할 수준이다. 선택 기준은 비용보다 (a) 한국어 검색 품질, (b) 국외 전송 여부, (c) 벡터 차원·호환성이다. 국외 전송을 피하려면 국내 API(Upstage, Naver)나 자체 호스팅을 검토해야 하지만, 두 국내 API의 현재 가격과 한국어 벤치는 미확인이다.

**[의견] 품질 검증 방법**: 공개 일기 샘플 200~300건에 대해 사람이 "비슷한 고민" 쌍을 라벨링하고, 후보 모델 2~3개의 Recall@10을 비교하는 것이 가장 확실하다. 공개 벤치마크는 일기 도메인과 다르다.

---

## 2. 벡터 검색 저장소

| 선택지 | 가격 | 비고 |
|---|---|---|
| pgvector (PostgreSQL 확장) | DB 비용에 포함 | 기존 Postgres/Supabase에 얹을 수 있음 [의견] |
| Supabase Pro | $25/월 + 컴퓨트 크레딧 $10 포함 (프로젝트 2개 예시 $35/월) [사실·제3자 인용] https://supabase.com/pricing (직접 열기 미확인) | pgvector 지원. 무료 플랜은 1주 비활성 시 일시정지 등 제약 [사실·제3자] |
| Pinecone, Qdrant | **미확인** (검색 실패) | 관리형 벡터 DB, 무료 티어 존재 여부 미확인 |

- 벡터 용량 감각: 1,024차원 float32 기준 벡터 1건 ≈ 4KB. 1만 건 ≈ 40MB, 10만 건 ≈ 400MB [의견·계산]. 이 규모는 pgvector로 충분하다.
- **[의견]** 공개 일기만 벡터화하고, 비공개 일기는 서버에 벡터를 저장하지 않는 것이 GUIDELINES 2-5(남의 비공개 일기는 매칭·학습 금지)와 맞다.

---

## 3. 주제 유사도 vs 문장 유사도

- **미조사 영역.** 이번 검색에서 "감정·고민 주제 유사도" 관련 출처를 확보하지 못했다.
- **[의견]** 일반 임베딩은 표현·어휘 유사도에 민감하다. 같은 고민("회사에서 무시당함")을 다르게 쓴 두 일기가 덜 가깝게 나올 수 있고, 반대로 단어만 겹치는 일기가 가깝게 나올 수 있다.
- **[의견] 대안 조합**
  1. LLM 또는 분류기로 일기에 **상황 태그**(예: 직장, 학교, 가족, 관계) + **감정 태그**(예: 불안, 외로움, 분노) 부여 → 태그 일치 + 임베딩 유사도를 가중 결합
  2. 임베딩 후 클러스터링(예: HDBSCAN, k-means)으로 주제 묶음을 만들고, 같은 묶음 안에서 매칭
- **[의견] 설계 주의**: 태그를 매칭 점수에 쓰면 사용자에게 "비슷한 고민" 이유를 설명하기 쉬워진다. 다만 태깅 자체가 민감정보 처리에 해당하므로 동의·처리 범위를 함께 설계해야 한다.

---

## 4. 콘텐츠 검수 (자해·자살·괴롭힘)

### 4-1. 상용 모더레이션 API

| 서비스 | 가격 | 한국어 | 상태 |
|---|---|---|---|
| OpenAI Moderation (omni-moderation-latest) | 무료 [사실] https://developers.openai.com/ko-KR/api/docs/models/omni-moderation-latest (검색 스니펫) | 한국어 지원 여부 **미확인**. 40개 언어 평가 발표는 있으나 한국어 포함 여부 확인 못함 [사실] https://openai.com/index/upgrading-the-moderation-api-with-our-new-multimodal-moderation-model/ | 자해 관련 카테고리 존재는 일반 지식이나 **이번 조사에서 확인 못함** |
| Google Perspective API | **서비스 종료 예정** [사실] 여러 자료가 2026년 말 종료로 안내 (https://perspectiveapi.com/ 공지, 벤더 자료는 2026-12-31 명시; 정확한 날짜는 미확인) | — | **사용 비추천.** 신규 도입 불가 수준 |
| Azure AI Content Safety | 무료 티어 텍스트 5,000 레코드/월. 1 레코드 = 최대 1,000자 (유니코드 코드포인트 기준). 유료 단가는 페이지에서 확인 불가 [사실] https://azure.microsoft.com/en-us/pricing/details/content-safety/ | 한국어 지원 **미확인** | 가격 표가 비어 있어 **미확인** |

**[사실]** Perspective API는 2026년 내 종료 공지가 여러 출처에서 확인됨 → 이 앱에서는 채택하지 않는다.

### 4-2. LLM 기반 분류 (Claude API)

- **Claude Haiku 5.5 단가** [사실] https://platform.claude.com/docs/en/about-claude/pricing (2026-12 조회)
  - 입력 $0.10/M, 출력 $0.50/M (프롬프트 100,000 토큰 이하)
  - 배치(50% 할인): 입력 $0.05/M, 출력 $0.25/M
  - 캐시 히트: 입력 $0.01/M
  - 100,000 토큰 초과 시 입력 $0.50/M, 출력 $2.50/M
- **1,000건당 검수 비용 (가정: 입력 1,000토큰[지침+일기], 출력 100토큰)** [의견·계산]
  - 실시간: 약 $0.15 / 1,000건
  - 배치: 약 $0.075 / 1,000건 (단, 배치는 ZDR 대상 아님 — 아래 6장 참고)
  - 공개 일기 월 1만 건 가정 시 실시간 약 $1.5/월 — 비용은 사실상 문제 없음
- **정확도 근거**: JMIR Medical Informatics 2026 (DOI 10.2196/73725) — 한·영 452건 벤치마크, 온라인 자살 관련 게시글 5단계 분류. GPT-4 최고 성능 F1: 불법 콘텐츠 66.46, 유해 콘텐츠 77.09. Few-shot이 zero-shot보다 개선. 한국어 은어·약어의 영어 번역 오류 지적 [사실] https://medinform.jmir.org/2026/1/e73725
  - 주의: 한국 언론은 이를 "정확도"로 보도했으나 논문은 F1을 보고함 [사실]
  - 주의: 이 연구는 **글의 유해성**(읽는 사람에게 해로운지)을 본 것이고, 작성자의 위험도 판단은 아님 [사실]
- **[의견] 결론**: LLM 검수는 "1차 필터 + 사람 검토"로만 쓴다. 검수 정확도는 F1 60~80대로 보고되어 있어, 자동 삭제가 아닌 **숨김 보류 → 운영자 확인** 흐름이 필요하다 (GUIDELINES 2-6 "AI 판정은 틀릴 수 있다").

### 4-3. 기기 내 키워드 규칙
- GUIDELINES 2-1-2 요구사항(기기 내 키워드 규칙 + AI 검수 병행)에 맞춰, 자해·자살 키워드 사전을 기기에서 먼저 돌리는 방식이 정석이다 [의견]. 사전의 한국어 은어 목록은 **미조사**.

---

## 5. 한국어 개인정보 자동 탐지·가림

- **사실**: 일반 개체명 인식(NER) 태그셋은 개인정보 유형을 모두 포함하지 못해 탐지 성능이 떨어질 수 있다는 한국 연구가 있다 [사실] https://koreascience.kr/article/CFKO202221536214050.page (제목·초록 수준 확인).
- **사실**: 2026년 발표 자료는 정규식 + 사전 + NER을 결합하고, 유형·위치·신뢰도를 기록한 뒤 마스킹·가명처리를 적용하는 하이브리드 구조를 설명 [사실] https://d2j16w31g89z0j.cloudfront.net/site/2026w/abs/0289-HIOTG.pdf (세부 미확인).
- **사실**: 대화형 텍스트에서는 개인정보가 **누구의 것인지** 판단하기 어렵다는 지적이 있음 [사실] (동국대 계열 연구, 상세 출처는 검색 결과 참고).
- **사실**: KoBERT 기반 개인정보 NER 연구 존재 [사실] https://mdpi.com/2076-3417/14/13/5682 (제목 수준 확인).
- **미확인**: 전화번호·학교명·주소 전용 도구. 특히 **학교명**은 일반 NER로 잡기 어렵다.
- **미조사**: 오픈소스 PII 도구(예: Microsoft Presidio 등)의 한국어 지원 여부.

**[의견] 권장 구성**
1. 전화번호, 이메일, SNS 아이디, 주민번호 형식: **정규식** (한국 휴대폰 010/011 등, 하이픈·공백 변형 포함) — 정확도가 높고 비용 0
2. 학교·회사·지역명: **사전 + 접미사 규칙**(예: "○○고등학교", "○○대학교", "○○동") + 운영자 검토
3. 이름: **NER + 사용자 입력 힌트 제거**. 이름은 가장 어렵다. 일기 본문에 나온 호칭(친구 이름 등)을 "가리기 권고"로 띄우는 UX가 현실적이다 [의견]
4. 결과는 **자동 치환이 아니라 "가림 제안" 화면**으로 제시 (GUIDELINES 2-3: 가리거나 수정을 권함)

---

## 6. AI API 데이터 정책 · 국외이전

### 6-1. Anthropic Claude API (공식 문서 확인)
- **[사실] 학습 사용**: 보관되는 데이터는 명시적 허락 없이 모델 학습에 쓰지 않는다고 명시. https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- **[사실] 기본 보관**: "프롬프트·응답은 기본적으로 보관되지 않는다"는 원칙이 있으나, 예외(Files API, Batch 29일, 플래그된 콘텐츠 최대 2년 등)가 있음.
- **[사실] ZDR (Zero Data Retention)**: 응답 후 프롬프트·응답을 저장하지 않는 옵션. **영업팀 문의로 조직 단위로 활성화**, 자동 적용 아님. 자동 적용 안 되는 항목 다수.
  - ZDR 대상 제외 예: Files API, Batch API(29일 보관), Code execution, MCP connector, Managed Agents, web_search·web_fetch 2026-02-09 이후 버전(기본 제외, `allowed_callers: ["direct"]`로 해제 가능)
  - ZDR 예외: 플래그된 콘텐츠·법적 보관 (최대 2년)
- **[사실] Covered Models**: Claude Fable·Mythos 계열은 30일 보관 필수로 ZDR 불가. **Haiku 5.5는 이 목록에 없음** → 이 페이지 기준 Legacy ZDR 적용 대상으로 읽힌다. 다만 최종 계약 확인 필요 (미확인).
- **[사실] 국내 리전**: 가격 문서 기준 추론 옵션은 `global`(기본)과 `us`(1.1배 요금). **한국 리전은 문서에서 확인 못함** → 국외 처리 전제로 설계해야 함.
- **[미확인] 표준 보관 기간**: 검색 결과 간 불일치(Claude Code 기준 30일 등). 상업 약관 원문 미확인.

**[의견] 핵심 시사점**: 검수 요청에 **Batch API를 쓰면 ZDR이 안 된다**. ZDR 계약을 받으려면 실시간 Messages API 사용이 조건이다.

### 6-2. Claude 가격 (2026-12 공식 문서 조회)
| 모델 | 입력 | 출력 |
|---|---|---|
| Haiku 5.5 (≤100K) | $0.10/M | $0.50/M |
| Haiku 4.5 | $1.00/M | $5.00/M |
| Sonnet 5.5 | $2.00/M | $10.00/M |
| Opus 5.5 | $4.00/M | $20.00/M |

[사실] https://platform.claude.com/docs/en/about-claude/pricing

### 6-3. OpenAI, Voyage, Upstage 데이터 정책
- **미조사 / 미확인.** OpenAI·Voyage 공식 페이지 접속 실패. 학습 미사용 기본값, ZDR 가능 여부, 보관 기간은 확인하지 못함.

### 6-4. 한국 개인정보보호법 (국외이전·처리위탁)
- **[사실]** 2023 개정으로 국외이전 허용 사유가 다양화됨: 정보주체 별도 동의, 계약 체결·이행을 위한 처리위탁·보관, 법률·조약의 특별 규정, 인증, 동등성 인정 (법 제28조의8 제1항) [사실] https://www.lawtimes.co.kr/news/articleView.html?idxno=211803
- **[사실]** 2025.9.16 개인정보보호위원회는 **EU** 개인정보보호 체계에 대해 동등성을 인정. 주민등록번호·개인신용정보는 동등성 인정만으로 이전 불가 [사실] https://www.lawtimes.co.kr/news/articleViewAmp.html?idxno=211803
- **[사실]** 2025.10.31 시행 "개인정보의 안전성 확보조치 기준" 개정 [사실] https://www.lawtimes.co.kr/news/articleViewAmp.html?idxno=213530
- **[사실]** 2026.6.25 개인정보위, 빗썸 국외이전 규정 위반으로 과징금·시정명령 의결 [사실] (출처: 검색 결과 lawtimes·BKL 계열 기사 — 개별 URL은 검색 결과 참고)
- **[미확인]** 미국 등 AI 제공사 소재국에 대한 동등성 인정 여부. 조사하지 못함.
- **[의견] 해석 (법률 자문 필요)**
  - AI API 사용은 보통 **처리위탁**(제26조)에 해당. 위탁 사실 고지·수탁자 관리 의무 발생.
  - 국외 소재 수탁사라면 제28조의8 요건(동의 또는 계약 이행 등) 중 하나를 충족하고, 처리방침에 국외이전 사실을 명시해야 한다. GUIDELINES 2-6 "국외 전송 여부를 처리방침과 동의에 명시"와 맞는다.
  - 일기는 건강·감정 관련 내용이 포함될 수 있어 **민감정보**(제23조) 처리 요건이 추가로 검토되어야 한다. 이 부분은 법률 검토가 필요하다.
  - 국내 AI(Upstage, Naver Cloud) 사용 시 국외이전 부담이 줄어들 수 있으나, 해당 사업자의 데이터 정책은 **미확인**.

---

## 7. 기기 내(on-device) 임베딩

- **[사실]** multilingual-e5-small(384차원, MIT 라이선스)에 대해 커뮤니티가 ONNX(int8, fp16 등)와 Core ML(int8, 4비트 팔레타이즈) 변환본을 공개. iPhone에서 짧은 입력 기준 수 ms 수준 지연을 보고했으나 **독립 검증 없음** [사실] https://huggingface.co/hotchpotch/vespa-onnx-intfloat-multilingual-e5-small , https://huggingface.co/StenmannsAr/lura-docs-models
- **[사실]** Android용 fp16 ONNX 및 순수 Kotlin 토크나이저 사례 존재 [사실] https://huggingface.co/memo-team/e5-small-koenhanja-fp16
- **[사실]** E5는 `query:` / `passage:` 접두사가 필요. 빠뜨리면 검색 품질이 떨어진다.
- **[사실]** 원시 E5 벡터는 유사도 분포가 치우쳐 있어(anisotropic) 절대 임계값으로 관련성을 자르기 어렵다는 관찰 있음 (커뮤니티 보고).
- **미확인**: 모델 파일 크기(MB), 저사양 기기 메모리·배터리 영향, 한국어 검색 품질 수치.

**[의견] 온디바이스의 한계**: 매칭 대상이 **서버의 공개 일기 벡터 전체**이므로, 쿼리 임베딩만 기기에서 하면 나머지 검색은 서버에서 일어난다. 완전한 온디바이스 매칭은 공개 일기 벡터 전체를 기기로 내려받아야 하므로 데이터 규모가 커지면 비현실적이다. 현실적 용도는 (a) 비공개 일기를 서버 전송 없이 기기에서 자체 분석(예: 부정적 키워드 감지 보조), (b) 쿼리 임베딩 기기 처리로 서버 전송 최소화 정도다. 단, 비공개 일기 기준 매칭은 결정 C(동의 시 해당 일기만 서버 분석)와 맞춰야 한다.

---

## 설계 시사점

### 추천 조합 (3안)

| 안 | 구성 | 월 비용 추정 (공개 일기 1만 건, 사용자 활성 가정 미정) | 장점 | 단점 |
|---|---|---|---|---|
| **A. 관리형 최소 구성** (추천) | 임베딩: OpenAI text-embedding-3-small 또는 Voyage-3 / 벡터: Supabase Pro(pgvector) / 검수: Claude Haiku 5.5 실시간 + 규칙 1차 | API 비용 약 $1~3 + DB $25 = **약 $30/월 전후** | 운영 가장 단순. 검증된 API. ZDR 협의 가능 | 국외 전송. 임베딩 API 데이터 정책 미확인 |
| **B. 국내·국외 혼합** | 임베딩: Upstage 또는 자체 호스팅 BGE-M3/KURE / 벡터: pgvector / 검수: Claude Haiku 5.5 | 서버 호스팅 비용 추가 (VM 가격 **미확인**) + 검수 $1~3 | 임베딩 데이터 국외 전송 회피 가능 | 자체 호스팅 운영 부담. 국내 API 가격·벤치 미확인 |
| **C. 최소 외부 전송** | 규칙 기반 자해·개인정보 1차 (기기 내) + 임베딩 기기 처리(e5-small) + 검수 LLM은 **공개 일기만** 실시간 호출 | 서버 DB 비용만 (약 $25/월) + LLM 검수 $1~3 | 비공개 일기 외부 전송 최소화 | 온디바이스 매칭 품질 미검증. 개발 공수 큼 |

- **[의견] 추천: 안 A로 시작, 안 C의 원칙(비공개 일기 외부 전송 없음)을 함께 적용.** 임베딩·검수 비용은 모두 월 수 달러 수준이라 비용 차이는 의미가 작다. 결정의 핵심은 **국외 이전 동의 설계**와 **검수 품질 검증**이다.
- 검수 정책(모든 공개 일기 LLM 검사 + 규칙 + 신고)은 세 안 모두 공통으로 둔다.

### 필수 설계 조건 (근거 기반)
1. 공개 일기만 임베딩·검수 대상 (GUIDELINES 2-5)
2. 비공개 일기 AI 분석 시 **별도 동의 + 국외 전송 고지** (2-5, 2-6)
3. 검수 API는 **실시간(비배치)** 호출로 ZDR 계약 조건 충족 여부 확인 (6-1)
4. Perspective API 채택 금지 (서비스 종료)
5. PII 가림은 자동 치환이 아닌 **제안 + 작성자 확인** 방식
6. 자해·자살 판정은 **숨김 보류 → 사람 검토** (4-2)

### 월 비용 추정 요약 (USD, 가정 명시)
- 임베딩 (공개 일기 1만 건 신규 + 쿼리 소량): $0.1 미만 ~ $0.3
- LLM 검수 (1만 건 실시간): 약 $1.5
- DB (Supabase Pro 기준): $25 (2026 가격, 시점 미확인)
- 합계: **약 $27 전후** (환율·세금 제외, 사용자 수 증가 시 DB 플랜 상향 별도)

---

## 미확인·조사 공백 목록
- Pinecone, Qdrant 가격 (검색 실패)
- Naver HyperCLOVA X 임베딩 가격·성능
- KoSimCSE 최신 한국어 비교
- OpenAI·Voyage 공식 가격 페이지 및 데이터 정책 (접속 실패)
- OpenAI Moderation 한국어 지원 여부, 자해 카테고리 세부
- Azure Content Safety 유료 단가, 한국어 지원
- 한국어 전화번호·학교명 전용 탐지 도구, 오픈소스 PII 도구의 한국어 지원
- 주제 유사도(감정·고민 태깅) 관련 학술 근거
- 미국 등 소재 AI 제공사에 대한 국외이전 요건 세부
- 온디바이스 모델 크기·기기 성능 실측
- Claude 표준 상업 보관 기간 (약관 원문)

## 필요한 추가 조사 (다음 단계)
1. developers.openai.com, docs.voyageai.com 접근 허용 후 가격·데이터 정책 재확인
2. 한국어 일기 샘플로 임베딩 후보 2~3종 Recall 비교 (실측)
3. 개인정보 처리 법률 검토 (국외이전·민감정보 동의 문구)

---

## 출처 목록
- https://platform.claude.com/docs/en/about-claude/pricing
- https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- https://platform.claude.com/docs/en/build-with-claude/zero-data-retention (리다이렉트 내용 포함)
- https://medinform.jmir.org/2026/1/e73725
- https://huggingface.co/nlpai-lab/KURE-v1
- https://huggingface.co/nixiesearch/multilingual-e5-small-onnx
- https://huggingface.co/memo-team/e5-small-koenhanja-fp16
- https://huggingface.co/hotchpotch/vespa-onnx-intfloat-multilingual-e5-small
- https://huggingface.co/StenmannsAr/lura-docs-models
- https://azure.microsoft.com/en-us/pricing/details/content-safety/
- https://openai.com/index/upgrading-the-moderation-API-with-our-new-multimodal-moderation-model/
- https://developers.openai.com/api/docs/models/text-embedding-3-small (검색 스니펫)
- https://developers.openai.com/ko-KR/api/docs/models/omni-moderation-latest (검색 스니펫)
- https://pricingsaas.com/companies/upstage
- https://aws.amazon.com/marketplace/pp/prodview-dldbdmws5l52i
- https://supabase.com/pricing (검색 스니펫)
- https://perspectiveapi.com/ (검색 스니펫)
- https://www.lawtimes.co.kr/news/articleView.html?idxno=211803
- https://www.lawtimes.co.kr/news/articleViewAmp.html?idxno=213530
- https://koreascience.kr/article/CFKO202221536214050.page
- https://mdpi.com/2076-3417/14/13/5682

---

> ❓ 결정 필요: 임베딩 제공자 — 국외 API(OpenAI/Voyage, 저비용·검증됨) vs 국내 API·자체 호스팅(국외 이전 회피, 운영 부담)
> ❓ 결정 필요: 공개 일기 검수를 실시간 LLM으로 할지, 규칙 + 신고 중심으로 시작할지 (비용은 무시 가능 수준, 정확도·운영 인력이 기준)
> ❓ 결정 필요: 비공개 일기 AI 분석 동의 문구와 국외이전 고지 방식 — 법률 자문 필요
> ❓ 결정 필요: Claude ZDR 계약 추진 여부 (영업팀 문의, 실시간 호출 전제)
> ❓ 결정 필요: 자해·자살 키워드 사전 구축 범위와 담당 (한국어 은어 목록 필요)
