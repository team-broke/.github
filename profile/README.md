<p align="center">
  <img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/logo.svg" width="96" alt="Robo-Advisor 로고" />
</p>

<h1 align="center">team-broke · Robo-Advisor</h1>
<p align="center"><strong>지금 비중을 바꿔야 할지, 이유와 함께 먼저 알려드려요.</strong><br/>강화학습 자산배분과 LLM 에이전틱 리서치를 결합한 설명 가능한 로보어드바이저</p>

<p align="center">
  <img src="https://img.shields.io/badge/Stable--Baselines3%20PPO-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="Stable-Baselines3 PPO" />
  <img src="https://img.shields.io/badge/SHAP%20%C2%B7%20ANOVA-8E44AD?style=flat-square" alt="SHAP · ANOVA" />
  <img src="https://img.shields.io/badge/LangGraph%20RAG-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph RAG" />
  <img src="https://img.shields.io/badge/Claude%20Haiku-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Haiku" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Next.js%2015-111111?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway" />
</p>

<p align="center">
  <a href="https://robo-advisor-production.up.railway.app/"><strong>서비스 열기</strong></a> ·
  <a href="https://robo-advisor-dashboard.up.railway.app/">분석 대시보드</a> ·
  <a href="https://github.com/team-broke/Robo-Advisor">저장소</a> ·
  <a href="https://github.com/team-broke/Robo-Advisor/blob/main/docs/report/final-report-review-20261203.pdf">연구 보고서 PDF</a>
</p>

---

## 서비스 소개

자산배분 엔진의 제안을 **지금 내 비중과 나란히 비교**하고, 바꾸면 감수해야 할 점과 그 근거를 함께 보여줍니다. 결정은 사용자가 하고, 서비스는 매매를 실행하지 않습니다.

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-landing.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-landing.png" width="100%" alt="비중 제안과 서비스 이용 흐름을 소개하는 랜딩 화면" /></a>

| 개요 | 조정안 비교 | 성과·위험 |
| :---: | :---: | :---: |
| <a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-overview.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-overview.png" width="100%" alt="데모 포트폴리오 구성, 가이드 답변, 엔진 비중 제안이 보이는 개요" /></a> | <a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-compare.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-compare.png" width="100%" alt="자산별 현재 비중과 엔진 제안, 변화 폭 및 감수할 점을 펼친 비교표" /></a> | <a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-performance.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-performance.png" width="100%" alt="PPO 누적 수익, 전략 비교, 위험 지표와 통계 검정 화면" /></a> |

[전체 서비스 화면 보기](#서비스-화면-갤러리)

| 비중 제안 | 근거 설명 | 리서치 | 위험 모니터 |
| :--- | :--- | :--- | :--- |
| 매월 PPO 정책이 6개 배분 모드 중 하나를 골라 11개 ETF와 현금의 목표 비중을 냅니다 | KernelSHAP으로 추세·상대추세·변동성 신호가 비중을 어떻게 움직였는지 보여줍니다 | DART 공시·네이버 뉴스·한국경제 RSS를 근거로 에이전트가 출처 달린 답을 만듭니다 | VaR·CVaR, 낙폭, Safe-Guard(MDD 15%) 상태와 리스크 태그를 보여줍니다 |

## 시스템 아키텍처

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/architecture-dark.png" />
    <img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/architecture.png" width="100%" alt="Robo-Advisor 아키텍처: Railway의 Next.js 웹과 Streamlit 대시보드가 FastAPI를 호출하고, FastAPI는 PostgreSQL·서빙 묶음·ChromaDB와 COPA 게이트웨이의 Claude Haiku를 쓴다. 학습 PC의 PPO·SHAP 결과가 서빙 묶음으로 배포된다." />
  </picture>
</p>

- **학습과 서빙 분리:** PPO 학습과 SHAP은 학습 PC에서만 돌립니다. 운영 API는 결정 표·기여도·지표만 담은 서빙 묶음을 해시로 검증해 읽습니다.
- **같은 API, 두 화면:** Next.js 웹(같은 출처 BFF, httpOnly 쿠키)과 Streamlit 분석 대시보드가 같은 FastAPI를 씁니다.
- **시점을 지키는 리서치:** 질문 시점에 이미 공개된 문서만 근거로 쓰고, 모든 주장에 원문 링크를 답니다.

<sub>아키텍처 그림은 <a href="https://github.com/wp230/stack-diagram">stack-diagram</a>으로 작성했습니다. HTML 원본은 <a href="https://github.com/team-broke/.github/tree/main/profile/assets">assets</a>에 있습니다.</sub>

## 핵심 결과

재학습 없이 평가한 2026년 1–11월 보류 구간입니다.

| 전략 | Sharpe | 누적수익률 | MDD |
| :--- | ---: | ---: | ---: |
| **상대 추세 PPO (서비스 모델)** | **1.399** | **+30.6%** | 15.2% |
| 월간 MVO | 0.752 | +15.3% | 27.7% |
| 월간 동일가중 | 0.071 | −0.3% | 22.9% |
| KOSPI·S&P 500(KRW) 50:50 | 0.542 | +11.2% | 34.5% |

성능 목표(동일가중 대비 Sharpe +0.2, 시장 대비 누적 +10%p)를 +1.33 / +19.3%p로 충족했습니다. 2018–2023 워크포워드 세 창은 미달했습니다. 자세한 한계는 연구 보고서에 있습니다.

## Team

| 포지션 | 팀원 | 담당 |
| :--- | :--- | :--- |
| **팀장 · API · 분석** | 남정현 [@NamJungHyeon](https://github.com/NamJungHyeon) | FastAPI 엔드포인트, 월간 MVO 백테스트, ANOVA 표본, PPO 설명 래퍼 |
| **통합 · 배포** | 정빈 [@b0e2](https://github.com/b0e2) | 서비스 통합·배포, 웹·API·리서치, 상대 추세 PPO 실험과 서빙 교체 |
| **강화학습** | 동환 [@senakim7](https://github.com/senakim7) | 12자산 PPO 모델, 관측·체결·보상 시점 분리, 성과·SHAP 제출 증빙 |
| **데이터 · 품질** | [@hayohiyo666-collab](https://github.com/hayohiyo666-collab) | 도메인 스키마, 수집 검증·회귀 테스트, 요구사항 추적표, 보고서 초안 |

## Repositories

| 저장소 | 설명 |
| :--- | :--- |
| [Robo-Advisor](https://github.com/team-broke/Robo-Advisor) | 데이터 파이프라인, PPO 학습·평가, SHAP·ANOVA, 리서치 에이전트, FastAPI, Next.js 웹, Streamlit, 배포 설정 |

## 서비스 화면 갤러리

실제 배포 웹에서 캡처했습니다. 로그인 후 화면은 데모 계정의 예시 포트폴리오를 사용했습니다. 이미지를 누르면 원본을 볼 수 있습니다.

<details>
<summary>전체 화면 9장 펼치기</summary>

#### 서비스 첫 화면

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-landing.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-landing.png" width="100%" alt="비중 제안과 서비스 이용 흐름을 소개하는 랜딩 화면" /></a>

#### 개요

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-overview.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-overview.png" width="100%" alt="데모 포트폴리오 구성, 가이드 답변, 엔진 비중 제안이 보이는 개요" /></a>

#### 조정안 비교

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-compare.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-compare.png" width="100%" alt="자산별 현재 비중과 엔진 제안, 변화 폭 및 감수할 점을 펼친 비교표" /></a>

#### 성과·위험

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-performance.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-performance.png" width="100%" alt="PPO 누적 수익, 전략 비교, 위험 지표와 통계 검정 화면" /></a>

#### 뉴스·공시

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-research.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-research.png" width="100%" alt="수집 문서 목록과 뉴스 문서 상세 화면" /></a>

#### 출처가 있는 리서치 답변

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-research-agent.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-research-agent.png" width="100%" alt="코스피 최근 위험 요인 질문에 원문 출처를 제시한 리서치 결과" /></a>

#### 포트폴리오 채팅

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-chat.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-chat.png" width="100%" alt="데모 포트폴리오의 주의점을 묻고 답변을 받은 채팅 화면" /></a>

#### 내 자산

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-portfolio.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-portfolio.png" width="100%" alt="데모 계정의 자산 5종과 자산군 구성 미리보기" /></a>

#### 모바일 개요

<a href="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-mobile-overview.png"><img src="https://raw.githubusercontent.com/team-broke/.github/main/profile/assets/web-mobile-overview.png" width="390" alt="모바일 하단 메뉴와 가이드 답변이 표시된 포트폴리오 개요" /></a>

</details>

<sub>교육·비상업 연구 목적의 프로젝트이며 투자 자문이나 권유가 아닙니다.</sub>
