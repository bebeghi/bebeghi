# 서혜연 · Hyeyeon Suh

- 부산외국어대학교 컴퓨터 공학과 (2023.3 ~ 2027.02 졸업예정) 

애플리케이션 개발 경험을 바탕으로 클라우드 인프라 구축과 서비스 운영으로 역량을 넓히고 있습니다.

<br>

## About Me

- **희망 직무**: Cloud Engineer
- **관심 분야**: Cloud Infrastructure · DevOps · SRE · Observability
- 팀 프로젝트에서 Kubernetes 운영 환경, 관측성 시스템 구성, Terraform 기반 AWS 인프라 구축을 담당했습니다.
- [BaroFit](https://github.com/Barofit-team) 프로젝트에서 프론트엔드 개발 및 백엔드 버그 수정에도 참여하며 서비스 전반의 개발 흐름을 경험했습니다.
- 애플리케이션 개발 경험을 바탕으로 서비스의 개발부터 배포, 운영까지 이해하는 클라우드 엔지니어를 목표로 하고 있습니다.

<br>

## Tech Stack

**Cloud & Infrastructure**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)

**Container & Orchestration**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**CI/CD & GitOps**<br>
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Observability**<br>
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white)
![Alloy](https://img.shields.io/badge/Alloy-F46800?style=flat-square&logo=grafana&logoColor=white)

**Performance Testing**<br>
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)

**Environment & Tools**<br>
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Development**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

<br>

## Projects

### Groovy (2026.07 ~. 2026.09)
**팀 프로젝트** · 담당: Cloud Infrastructure, Observability, Performance Testing

- Kubernetes 기반 마이크로서비스 운영 환경 구성
- Helm 및 ArgoCD 기반 배포 환경 구성
- Prometheus, Grafana, Loki, Tempo, Alloy 기반 관측성 환경 구축 및 개선
- Amazon EKS 기반 서비스 운영
- HPA 및 Cluster Autoscaler 동작 검증
- k6 부하 테스트, 리소스 사용량 분석 및 트러블슈팅

> 소스 코드는 팀 Organization에서 비공개로 관리하고 있습니다.

### BaroFit (2026.09 ~ 진행 중)

**팀 프로젝트** · 담당: AWS Infrastructure, DevOps, Frontend Development

AI 기반 운동 자세 분석·코칭 모바일 애플리케이션으로, AWS 인프라 구축 및 서비스 배포 환경 구성을 주로 담당하고 있습니다. 프론트엔드 개발과 백엔드 오류 수정에도 참여하고 있습니다.

**주요 구현 및 완료 사항**

- Terraform으로 VPC, Public/Private Subnet, NAT Gateway, Routing 구성
- S3 기반 Terraform Remote State 구성
- Amazon EKS 클러스터 및 Managed Node Group 구성
- Amazon ECR 컨테이너 이미지 저장소 구성
- EKS Add-on 및 Pod Identity 기반 IAM 권한 구성
- React Native 기반 프론트엔드 기능 개발
- MediaPipe 자세 분석 모듈 통합 및 iOS 실기기 동작 검증

**진행 중**

- Kubernetes 접근 권한 관리
- 클라우드 네이티브 서비스 배포 환경 구성
- 백엔드 일부 기능의 오류 분석 및 버그 수정

**관련 링크**: [BaroFit Organization](https://github.com/Barofit-team)

> 소스 코드는 팀 Organization에서 비공개로 관리하고 있습니다.
### [CareerFit](https://github.com/bebeghi/careerfit) (2026.10 ~ 진행 중)

**개인 졸업작품** · 취업 지원 및 면접 준비 관리 웹 서비스

서비스 기획부터 프론트엔드, 백엔드 개발 및 컨테이너 실행 환경 구성까지 직접 진행하고 있습니다.

**주요 구현 및 완료 사항**

- React, TypeScript, Node.js(Express), SQLite로 개발
- Docker Compose 기반 컨테이너 실행 환경 구성 (Nginx Reverse Proxy + API 서버)
- Health Check 및 Graceful Shutdown 적용
- Docker Named Volume으로 SQLite 데이터 영속성 관리
- API 테스트 및 실행 환경 검증

**향후 확장 계획**

- 사용자 인증 및 접근 권한 관리 기능 구현
- AWS 기반 서비스 배포 및 운영 환경 구축
- GitHub Actions 기반 CI/CD 파이프라인 구성
- 서비스 모니터링 및 로그 수집 환경 구축
- 부하 테스트를 통한 서비스 성능 검증 및 개선
