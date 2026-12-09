---
title: "2026-12-09 ZeroOps로 가는 길: Agentic AI 시대, 운영 자동화는 '맥락'과 '거버넌스'로 완성된다"
date: 2026-12-09T10:24:51.804449+09:00
tags: ["agentic-ai", "context-engineering", "ai-governance"]
---
## Agentic AI, 자율성은 단계적으로 커진다

최근 운영(Ops) 현장에서 화두는 더 이상 '자동화 여부'가 아니라 '자율성의 수준'이다. Cloud Security Alliance는 자동차 자율주행 표준(SAE J3016)을 본떠 AI 에이전트의 자율성을 0단계(관찰만)부터 5단계(완전 자율)까지 나누는 프레임워크를 제시했고, Gartner 역시 모든 에이전트를 동일하게 취급하지 말고 의도된 최고 자율성 수준별로 검증 게이트를 두라고 권고한다. ([Cloud Security Alliance](https://cloudsecurityalliance.org/articles/levels-of-autonomy), [Gartner](https://www.gartner.com/en/documents/7535185)) 실제로 업계에서 통용되는 경로는 대체로 비슷하다. 사람이 묻고 에이전트가 조사해 답하는 '보조' 단계 → 에이전트가 해결책을 제안하고 사람이 승인하는 단계 → 에이전트가 먼저 행동하고 사람이 사후 리뷰하는 단계 → 궁극적으로 에이전트가 결과(outcome) 자체를 책임지는 단계로 이어진다. Microsoft의 Azure SRE Agent도 이런 단계별 자율성 설정을 지원하며, 재시작·스케일링·롤백 같은 조치를 정책 가드레일과 사람의 승인 범위 안에서 추천하거나 직접 실행하도록 설계돼 있다. ([Azure SRE Agent](https://azure.microsoft.com/en-us/products/sre-agent))

## 모델이 아니라 '맥락'이 자산이다

모델은 언제든 교체 가능하지만 조직이 쌓아온 맥락은 그렇지 않다는 통찰은 업계 공통의 흐름으로 자리 잡고 있다. DORA의 2025년 AI Capabilities Model은 '단순 프롬프트를 넘어 내부 문서와 코드베이스에 AI를 안전하게 연결하는 것'을 핵심 역량으로 명시하며 이를 context engineering이라 부른다. ([DORA AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model)) 같은 보고서는 AI 도입의 효과가 도구 자체보다 데이터 생태계의 질, 버전관리, 플랫폼 품질 같은 '주변 역량'에 더 크게 좌우된다고 강조한다. JetBrains와 Neo4j 등도 context engineering을 소스코드(지금 무엇이 동작하는지), 지식베이스(실제 운영 경험과 트라이벌 날리지), 과거 인시던트 기록을 결합해 지속적으로 큐레이션하는 작업으로 정의하며, 무분별하게 모든 데이터를 쌓으면 'context rot'로 인한 할루시네이션이 발생한다고 경고한다. ([Neo4j](https://neo4j.com/blog/agentic-ai/context-engineering-vs-prompt-engineering/), [JetBrains](https://www.jetbrains.com/pages/ai-agents/architecture/context-engineering/))

## 신뢰는 거버넌스에서 나온다

에이전트가 더 큰 권한을 가질수록 엔터프라이즈가 요구하는 것은 결과물이 아니라 증빙이다. Okta는 에이전트를 조직의 1급 시민(identity)으로 취급해 권한·모니터링·정책 통제를 적용해야 한다고 설명하고, IBM은 에이전트가 사람의 토큰을 재사용하면 감사 추적이 끊기고 책임이 불명확해진다고 지적하며 고유 식별자, 엔드투엔드 감사 기록, 즉시 철회 가능한 권한을 권고한다. ([Okta](https://www.okta.com/identity-101/ai-agent-governance/), [IBM](https://www.ibm.com/think/insights/accountability-gap-autonomous-ai)) DigiCert는 한 걸음 더 나가 암호학적으로 검증 가능한 '에이전트 신원증명'으로 소유자와 권한 범위를 명시해야 한다고 주장한다. ([DigiCert](https://www.digicert.com/blog/ai-agent-governance)) 읽기 권한부터 시작해 리뷰 단계를 거쳐 점진적으로 쓰기 권한을 확장하고, 모든 행동을 기록하며, 사람이 개입할 에스컬레이션 지점을 명확히 두는 접근은 이런 거버넌스 원칙과 정확히 맞아떨어진다.

## 결과와 비용을 함께 추적해야 진짜 ZeroOps

DORA 2025 보고서의 핵심 메시지는 'AI는 증폭기(amplifier)'라는 것이다. 즉 이미 좋은 조직은 AI로 더 좋아지고, 취약한 조직은 더 취약해진다. ([DORA Report 2025](https://blog.google/technology/developers/dora-report-2025/)) 실제로 AI 도입은 처리량(throughput)을 높였지만 안정성과는 여전히 부정적 관계를 보였다는 점은, 속도만 쫓다가 신뢰를 잃는 함정을 경고한다. 그래서 토큰 사용량과 비용을 기능·인시던트 단위로 추적해 '이 결과를 내는 데 실제로 얼마가 들었는가'를 수치화하는 작업이 중요해진다. 이는 DORA가 강조하는 '작게 시작해 검증 가능한 단위로 쪼개라'는 원칙과도 궤를 같이한다.

## 실전 도입을 위한 제언

한 번에 조직 전체를 자동화하려 하지 말고, 반복적으로 반복되는 작은 문제 하나를 명확한 경계와 함께 정의해 에이전트에게 맡기는 것이 출발점이다. 소스코드·지식베이스·인시던트 히스토리를 연결해 맥락을 큐레이션하고, 식별자·감사로그·롤백 계획 같은 거버넌스 장치를 먼저 갖춘 뒤 권한을 단계적으로 넓혀가는 순서가 여러 프레임워크와 사례에서 공통적으로 확인된다. 결과와 비용을 함께 측정해 승진(더 많은 자율성)과 강등(권한 회수)을 데이터로 결정하는 체계를 만들면, ZeroOps는 과장된 슬로건이 아니라 측정 가능한 여정이 될 수 있다.

## 🔗 참고 자료 (작성 중 열람한 자료)

- [Cloud Security Alliance - Levels of Autonomy](https://cloudsecurityalliance.org/articles/levels-of-autonomy) — 에이전트 자율성을 0~5단계로 구분하는 프레임워크, 자동차 자율주행 단계와 유사한 구조
- [Gartner - AI Agent Autonomy Classification](https://www.gartner.com/en/documents/7535185) — 에이전트별 자율성 수준에 따라 검증 게이트를 다르게 둬야 한다는 권고
- [Azure SRE Agent](https://azure.microsoft.com/en-us/products/sre-agent) — 실제 운영 환경에서 단계별 자율성과 사람 승인 가드레일을 적용하는 Microsoft의 SRE 에이전트 사례
- [DORA - Introducing the AI Capabilities Model](https://cloud.google.com/blog/products/ai-machine-learning/introducing-doras-inaugural-ai-capabilities-model) — context engineering을 7가지 핵심 역량 중 하나로 정의
- [Neo4j - Context Engineering vs Prompt Engineering](https://neo4j.com/blog/agentic-ai/context-engineering-vs-prompt-engineering/) — context rot와 과도한 데이터 연결의 위험성 설명
- [Okta - AI Agent Governance](https://www.okta.com/identity-101/ai-agent-governance/) — 에이전트를 1급 시민 신원으로 취급하고 권한·모니터링 통제를 적용해야 한다는 원칙
- [IBM - The Accountability Gap in Autonomous AI](https://www.ibm.com/think/insights/accountability-gap-autonomous-ai) — 토큰 재사용으로 인한 감사 추적 단절과 책임 공백 문제 지적
- [Google Blog - DORA Report 2025](https://blog.google/technology/developers/dora-report-2025/) — AI를 '증폭기'로 규정하며 처리량 증가와 안정성 저하가 동시에 나타난다는 조사 결과
