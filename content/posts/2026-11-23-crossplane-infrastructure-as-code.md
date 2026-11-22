---
title: "2026-11-23 Crossplane로 시작하는 Infrastructure as Code"
date: 2026-11-23T01:05:35.225907+09:00
tags: ["crossplane", "infrastructure-as-code", "platform-engineering", "tech-brief"]
---
## 오늘의 기술 토픽

> **Infrastructure as Code with Crossplane**

이 밋업은 별도의 발표 녹취록 없이 Crossplane을 중심으로 한 Infrastructure as Code(IaC) 흐름을 정리한 기술 브리프입니다. Kubernetes API를 확장해 클라우드 리소스를 선언적으로 관리하는 Crossplane의 개념과, 이를 둘러싼 Terraform, OpenTofu, GitOps 도구들의 관계를 소개합니다. 전통적인 IaC 도구와 Kubernetes-native 접근 방식의 차이를 통해 플랫폼 엔지니어링이 어디로 향하고 있는지를 짚어봅니다.

## 🔑 핵심 요점

- Crossplane은 Kubernetes API와 컨트롤러 패턴을 이용해 클라우드 인프라 리소스를 선언적으로 관리하는 오픈소스 프로젝트입니다.
- Terraform이나 OpenTofu 같은 전통적 IaC 도구는 CLI와 상태 파일(state) 기반으로 동작하지만, Crossplane은 쿠버네티스 클러스터 자체를 컨트롤 플레인으로 사용합니다.
- Crossplane의 Composition과 XRD(Composite Resource Definition) 기능을 사용하면 여러 클라우드 리소스를 하나의 커스텀 API로 추상화해 플랫폼 팀이 셀프서비스 환경을 제공할 수 있습니다.
- GitOps 도구(Argo CD 등)와 결합하면 인프라 변경도 애플리케이션 배포처럼 Git 저장소를 단일 진실 소스로 삼아 관리할 수 있습니다.
- 최근 커뮤니티는 Terraform의 라이선스 변경 이후 OpenTofu 같은 오픈소스 대안과 Crossplane 같은 쿠버네티스 네이티브 접근을 함께 주목하고 있습니다.
- IaC 도구 선택은 '얼마나 쿠버네티스 중심 워크플로우에 맞추고 싶은가'에 따라 달라지는 트레이드오프입니다.

## 🛠 핵심 기술 쉽게 이해하기

### Crossplane

Crossplane은 Kubernetes의 Custom Resource와 컨트롤러 패턴을 확장해 AWS, GCP, Azure 같은 클라우드 제공자의 리소스를 Kubernetes API 오브젝트처럼 선언적으로 관리할 수 있게 해주는 오픈소스 프로젝트입니다. 즉, kubectl apply 한 번으로 데이터베이스나 네트워크 같은 실제 클라우드 자원을 생성하고 관리할 수 있습니다.

**왜 필요한가** — 여러 클라우드와 애플리케이션을 하나의 쿠버네티스 컨트롤 플레인에서 일관되게 관리하고, 플랫폼 팀이 개발자에게 셀프서비스 인프라 API를 제공하기 위해 사용합니다.

**발표에서는** — 이번 브리프의 중심 주제로, Crossplane이 쿠버네티스 네이티브 방식으로 IaC를 구현하는 핵심 도구로 다뤄집니다.

### Terraform / OpenTofu

Terraform은 HashiCorp가 만든 대표적인 IaC 도구로, HCL 코드로 인프라를 선언하고 상태 파일로 변경 내역을 추적합니다. OpenTofu는 Terraform의 라이선스 변경 이후 등장한 오픈소스 포크입니다.

**왜 필요한가** — 코드로 인프라를 관리해 수동 설정의 실수를 줄이고 변경 이력을 추적 가능하게 만들기 위해 사용합니다.

**발표에서는** — Crossplane과 비교 대상으로 언급되며, CLI/상태 파일 기반 모델과 쿠버네티스 컨트롤러 기반 모델의 차이를 설명하는 데 쓰입니다.

### Kubernetes CRD / Operator 패턴

Custom Resource Definition(CRD)과 Operator는 쿠버네티스 API를 확장해 애플리케이션이나 인프라의 원하는 상태(desired state)를 정의하고, 컨트롤러가 이를 지속적으로 실제 상태와 맞춰주는 쿠버네티스의 핵심 확장 메커니즘입니다.

**왜 필요한가** — 쿠버네티스가 기본적으로 지원하지 않는 리소스 타입을 선언적이고 자동화된 방식으로 관리하기 위해 사용합니다.

**발표에서는** — Crossplane이 동작하는 기반 원리로 설명되며, Crossplane의 Composition과 XRD가 이 패턴 위에 구축되어 있다는 맥락에서 언급됩니다.

### Argo CD (GitOps)

Argo CD는 Git 저장소에 정의된 선언적 매니페스트를 쿠버네티스 클러스터 상태와 지속적으로 동기화해주는 GitOps 도구입니다.

**왜 필요한가** — 애플리케이션뿐 아니라 인프라 리소스 변경도 Git을 통해 추적·검토·자동 적용하기 위해 사용합니다.

**발표에서는** — Crossplane의 Composition/Claim 매니페스트를 Git으로 관리하고 배포하는 GitOps 워크플로우의 조합 사례로 언급됩니다.

## 🧭 추구 방향과 흐름

- **Kubernetes를 범용 컨트롤 플레인으로 사용** — Crossplane은 쿠버네티스를 애플리케이션 배포뿐 아니라 클라우드 인프라 전체를 관리하는 범용 컨트롤 플레인으로 확장하려는 흐름을 보여줍니다. 이는 별도의 IaC 도구 없이도 쿠버네티스 생태계의 RBAC, 감사 로그, 선언적 API를 그대로 인프라 관리에 재사용할 수 있다는 점이 근거입니다.
- **플랫폼 엔지니어링과 셀프서비스** — Crossplane의 Composition/XRD 기능은 플랫폼 팀이 복잡한 클라우드 리소스를 단순한 커스텀 API로 추상화해 개발자에게 제공하는 '플랫폼을 제품처럼' 만드는 방향을 지향합니다.
- **GitOps 기반 인프라 관리** — 인프라 변경을 애플리케이션 배포와 동일한 Git 중심 워크플로우로 통합하려는 경향이 강해지고 있으며, Argo CD와 Crossplane의 조합이 그 대표적인 예로 언급됩니다.
- **오픈소스 IaC 생태계의 다변화** — Terraform의 라이선스 변경 이후 OpenTofu 같은 포크와 Crossplane 같은 쿠버네티스 네이티브 대안이 함께 부상하면서, 특정 벤더에 종속되지 않는 IaC 선택지가 늘어나는 방향으로 가고 있습니다.

## 🚀 바로 활용하기

1. 로컬 환경에 kind나 minikube로 쿠버네티스 클러스터를 띄우고 Crossplane 공식 문서의 Get Started 가이드를 따라 설치해보세요.
2. AWS/GCP 중 하나의 Provider를 설치해 간단한 리소스(예: S3 버킷, Storage Bucket)를 Crossplane Managed Resource로 생성해보세요.
3. Composition과 XRD를 사용해 여러 리소스를 묶은 커스텀 API를 만들어보고, Claim으로 호출해보세요.
4. Argo CD를 함께 설치해 Crossplane 매니페스트를 Git 저장소로 관리하는 간단한 GitOps 흐름을 구성해보세요.

## 🔗 참고 자료

- [Crossplane 공식 홈페이지](https://www.crossplane.io) — Crossplane의 개념, 설치 방법, Provider 목록을 확인할 수 있는 공식 사이트
- [Kubernetes 공식 문서](https://kubernetes.io) — CRD, Operator 패턴 등 Crossplane이 기반하는 쿠버네티스 핵심 개념 설명
- [Argo CD 공식 문서](https://argo-cd.readthedocs.io) — GitOps 기반으로 Crossplane 리소스를 배포하는 방법을 참고할 수 있는 문서
- [OpenTofu 공식 홈페이지](https://opentofu.org) — Terraform의 오픈소스 포크로, 전통적 IaC 도구와의 비교 맥락에서 참고
- [CNCF (Cloud Native Computing Foundation)](https://www.cncf.io) — Crossplane이 속한 클라우드 네이티브 생태계와 관련 프로젝트 현황 확인
