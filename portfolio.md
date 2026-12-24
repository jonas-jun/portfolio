# 민준호

**모델링 엔지니어 · 네이버 플레이스**

이미지 분류에서 시작해 멀티모달 검색, 텍스트 검색, LLM 에이전트로 영역을 넓혀 왔습니다. 데이터셋 구축부터 모델 학습, 평가, 서빙까지 직접 맡고, 작은 모델로 필요한 성능을 내는 데 강점이 있습니다.

## 할 수 있는 일

| 역량 | 내용 |
|---|---|
| **LLM 에이전트 설계** | 요청을 단계별로 계획하고 결과에 따라 다시 계획하는 구조, 멀티 에이전트 오케스트레이션, 가드레일과 되묻기까지 설계하고 구현합니다 |
| **LLM 학습과 경량화** | SFT, DPO, GRPO로 목적에 맞는 모델을 학습하고, 비용과 성능을 비교해 서비스에 맞는 크기를 고릅니다 |
| **도메인 검색 모델 개발** | 텍스트와 이미지 검색 모델을 도메인에 맞게 학습하고, 임베딩 차원을 줄여 검색 비용을 낮춥니다 |
| **데이터셋과 평가 체계 구축** | 정답이 없는 문제에서 학습 데이터를 만들고, 골든셋과 LLM Judge로 품질을 측정합니다 |
| **서빙과 운영 개선** | 모델을 배포한 뒤 실서비스 로그에서 결함을 찾아 원인을 가르고, 데이터와 코드에 반영합니다 |

## 기술 이력

| 기간 | 프로젝트 | 핵심 기술 | 결과 |
|---|---|---|---|
| 2026. 11 – 현재 | **Place Agent Phase 3** | Plan-Replan, ICL, SFT/GRPO | Planner 등 4개 모듈 담당 |
| 2026. 03 – 10 | **Place Agent Phase 2** | A2A, LoRA SFT/DPO, vLLM | 서빙 모델 9회 이상 교체 |
| 2026. 02 – 04 | **에이전트용 검색 모델** | 데이터 생성, MRL, XTR | 식당 · 미용실 검색기 학습 |
| 2025. 12 – 2026. 01 | **리뷰 속성 분석** | ModernBERT, LoRA SFT | 195개 속성별 감성 분석 |
| 2025 | **AI 브리핑 검색 모델** | MRL, XTR, DeepSpeed | NAVER DAN 25 발표 |
| 2024. 09 – 12 | **멀티모달 이미지 검색** | CLIP, Continual Learning | 검색 의도별 이미지 노출 |
| 2023 | **이미지 통합 분류** | VLM, PEFT | 모델 7개를 1개로 통합 |
| 2022 | **이미지 품질 측정** | Knowledge Distillation | PyTorch 공식 블로그 게재 |

## 기술 스택

| 영역 | 기술 |
|---|---|
| **에이전트** | Plan-Replan, 멀티 에이전트(A2A) 오케스트레이션, In-Context Learning, Structured Output, 가드레일 |
| **모델 학습** | LoRA SFT, DPO, GRPO, Knowledge Distillation, Continual Learning, Ray Train, Lightning, DeepSpeed |
| **검색 · 임베딩** | In-domain Retriever, MRL, XTR, CLIP, Hard Negative 생성, Hybrid Search |
| **데이터 · 평가** | LLM 기반 데이터 합성, 골든셋 설계, LLM Judge, 실서비스 로그 기반 결함 분석(Langfuse) |
| **서빙 · 운영** | vLLM, KServe, GCP Cloud Run, Streamlit |

## 주요 프로젝트

### Place Agent Phase 3: Plan-Replan 기반 에이전트

**2026. 11 – 현재** · `Plan-Replan` `In-Context Learning` `SFT/GRPO` `Guardrail`

> 한 턴을 여러 단계(stage)로 나눠 계획하고, 실행 결과에 따라 다시 계획하는 에이전트. Planner · Gate · Clarify · Aggregate 4개 모듈을 담당

- **Planner:** 검색 · 검증 · 경로 · 예약의 실행 순서를 LLM이 계획하고, 결과가 부족하면 재계획. 잘못된 계획은 규칙 기반 planner로 대체
- **Gate:** 유해하거나 서비스 범위를 벗어난 요청을 차단. encoder와 decision 모델을 각각 학습해 비교하고 encoder를 채택, **오탐 20% → 7%**
- **Clarify · Aggregate:** 정보가 부족하면 선택지를 만들어 되묻고, 여러 단계의 결과를 근거와 함께 하나의 답으로 구성
- **평가:** 정답 계획 약 1,000건의 골든셋 구축. 확정 정답을 263 → 797건으로 늘리는 동안 **계획 정확도 약 75% → 91%**
- **학습 실험:** Qwen4-35B-A3B를 SFT → GRPO로 학습해 ICL 대비 정답 426.75 → 443건. 서빙은 ICL 유지

### Place Agent Phase 2: 멀티 에이전트 Planner

**2026. 03 – 2026. 10** · `A2A` `Orchestration` `SFT/DPO` `LLMOps`

> 매 턴 어느 에이전트가 무엇을 어떤 순서로 할지 정하는 Planner를 설계부터 학습, 서빙, 운영까지 담당

- **구조 통합:** 여러 단계로 나뉘어 있던 분류와 라우팅을 모델 호출 한 번으로 통합. 검색 → QnA → 예약으로 이어지는 복합 요청과 병렬 실행 지원
- **모델 학습:** Gemma-4 E4B를 LoRA SFT/DPO로 개선. **라우팅 정확도 0.946 → 0.975**, 예약 연계 오류 29건 → 3건
- **비용 판단:** 26B MoE와 비교해 성능 우위가 없음을 확인하고, 서빙 비용이 낮은 4B급 모델 유지
- **데이터 · 평가:** 학습 7.3만 건, 평가 6.4천 건을 버전 단위로 관리. 정량 지표와 LLM Judge를 함께 써서 정답 데이터의 오류까지 검출

### 플레이스 검색 모델 (IR Encoder)

**2025 · 2026. 02 – 2026. 04** · `Retriever` `MRL` `XTR` `Multi-node Training`

> AI 브리핑과 에이전트가 근거로 쓸 리뷰와 문서를 찾는 도메인 특화 검색 모델

- **AI 브리핑용:** 음식점 · 숙박 도메인의 query-document 데이터셋 385만 건을 만들어 학습. **Recall 0.39 → 0.65**
- **에이전트용:** 식당 200만 건, 미용실 150만 건 규모의 데이터셋을 생성하고 도메인별 검색기 학습
- **효율화:** MRL로 임베딩을 1024 → 64차원으로 줄이고 XTR 도입
- **공유:** NAVER DAN 25 컨퍼런스에서 직접 발표

### 리뷰 속성 분석 (Aspect-Based Sentiment Analysis)

**2025. 12 – 2026. 01** · `SFT` `ModernBERT` `LLM Judge`

> 리뷰에서 195개 속성별 긍정 · 부정과 근거 구절을 함께 찾아 사업자 대시보드에 제공

- **소형화:** 0.4B encoder로 **정확도 0.80**을 달성해 GPT-5.2(0.79)와 대등한 수준 확보
- **데이터:** 소수의 골든셋으로 프롬프트를 최적화한 뒤 학습셋으로 확장
- **서빙 비용:** 전체 문장 생성과 단일 토큰 확률 방식을 비교해 추론 최적화

### 이미지 모델

**2022 – 2024** · `CLIP` `VLM` `Knowledge Distillation`

> 플레이스 이미지의 검색, 분류, 품질 측정

- **멀티모달 검색 (2024):** 풍경과 음식 접사처럼 도메인마다 다른 의도를 special token으로 구분. 새 데이터를 학습해도 기존 성능을 유지하도록 Continual Learning 적용
- **통합 분류 (2023):** 음식, 분위기, 영수증 등 7개 분류 모델을 VLM 하나로 통합
- **품질 측정 (2022):** CLIP의 지식을 EfficientNet으로 증류해 **170M → 10M**으로 줄이고 CPU로 서빙. Intel과 협업해 PyTorch 공식 블로그에 사례 게재

## 개인 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| **dart-agent** (2026. 10 – 현재) | 공시 문서 Q&A 에이전트. 수집, 파싱, 청킹, 하이브리드 검색까지 구현했고 에이전트와 배포는 진행 예정 | OpenSearch, bge-m3, XBRL |
| **Fin-Aily** (2026. 01 – 현재) | 공시와 뉴스를 분석해 투자 리포트를 만드는 웹서비스. 국내 · 글로벌 버전 | GCP Cloud Run, Supabase, Vercel |
| **Chat2Order** (2026. 03 시작, 운영 종료) | 판매자의 채팅 주문을 엑셀 주문서로 바꾸는 서비스. 기획부터 운영까지 1인 개발 | Gemini API, Pydantic, Railway |

## 링크

- LinkedIn: <https://www.linkedin.com/in/junho-m-60a1831b7/>
- NAVER DAN 25 발표: <https://dan.naver.com/25/sessions/691>
- PyTorch 공식 블로그: <https://pytorch.org/blog/ml-model-server-resource-saving/>
- 논문 스터디: <https://github.com/jonas-jun/AiPapers/issues>
- Fin-Aily: [국내](https://fin-aily-kr.vercel.app/) · [글로벌](https://fin-aily-us.vercel.app/)
