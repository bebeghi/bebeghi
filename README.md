# Aspiring Cloud Engineer

컴퓨터공학 전공 · KT Cloud Cloud-Native Bootcamp 참여

애플리케이션 개발 경험을 바탕으로 클라우드 인프라 구축과 서비스 운영으로 역량을 넓히고 있습니다.

<br>

## About Me

- **희망 직무**: Cloud Engineer
- **관심 분야**: Cloud Infrastructure · DevOps · SRE · Observability
- 팀 프로젝트에서 Kubernetes 운영 환경, 관측성 구성, Terraform 기반 AWS 인프라를 담당했습니다.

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
![Linux](https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Development**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

<br>

## Projects

### Groovy
**팀 프로젝트** · 담당: Cloud Infrastructure, Observability, Performance Testing

- Kubernetes 기반 마이크로서비스 운영 환경 구성
- Helm 및 ArgoCD 기반 배포 환경 구성
- Prometheus, Grafana, Loki, Tempo, Alloy 기반 관측성 환경 구축 및 개선
- Amazon EKS 기반 서비스 운영
- HPA 및 Cluster Autoscaler 동작 검증
- k6 부하 테스트, 리소스 사용량 분석 및 트러블슈팅

> 소스 코드는 팀 Organization에서 비공개로 관리하고 있습니다.

### BaroFit
**팀 프로젝트 (진행 중)** · 담당: AWS Infrastructure, DevOps

AI 기반 운동 자세 분석·코칭 모바일 애플리케이션의 AWS 인프라를 담당하고 있습니다.

**작성 완료**
- Terraform으로 VPC, Public/Private Subnet, NAT Gateway, Routing 구성
- S3 기반 Terraform Remote State 구성
- Amazon EKS 클러스터 및 Managed Node Group 구성
- Amazon ECR 컨테이너 이미지 저장소 구성
- EKS Add-on 및 Pod Identity 기반 IAM 권한 구성

**진행 중**
- Kubernetes 접근 권한 관리
- 클라우드 네이티브 서비스 배포 환경 구성

> 소스 코드는 팀 Organization에서 비공개로 관리하고 있습니다.

### [CareerFit](https://github.com/bebeghi/careerfit)
**개인 졸업작품** · 취업 지원 및 면접 준비 관리 웹 서비스

- React, TypeScript, Node.js(Express), SQLite로 개발
- Docker Compose 기반 컨테이너 실행 환경 구성 (Nginx Reverse Proxy + API 서버)
- Health Check 및 Graceful Shutdown 적용
- Docker Named Volume으로 SQLite 데이터 영속성 관리
- API 테스트 및 실행 환경 검증

### [Fitness Training System](https://github.com/bebeghi/fitness-training-system)
**이전 프로젝트** · Python, OpenCV, MediaPipe, Pygame

- 웹캠 영상에서 관절 좌표를 추출해 스쿼트 자세를 판정하는 프로그램
- 무릎 각도, 상체 기울기, 고관절 위치를 개인별 기준값과 비교해 잘못된 자세 경고
