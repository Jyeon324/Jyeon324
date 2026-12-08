<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F8BFF,100:23D5AB&height=200&section=header&text=Jongyeon%20Choi&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=Cloud%20and%20Backend%20Engineer&descAlignY=56&descSize=18"/>

### 반복되는 일은 도구로, 장애는 원인부터 고치는 클라우드·백엔드 개발자 최종연입니다

<a href="mailto:rhgid0203@naver.com"><img src="https://img.shields.io/badge/Email-rhgid0203@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white" height="28"/></a>
</div>

## Tech Stack
| 분류 | 기술 |
|:--|:--|
| **Language** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"/> <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/> |
| **Backend** | <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/> |
| **Database** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/> |
| **Cloud** | <img src="assets/aws.svg"/> <img src="https://img.shields.io/badge/NAVER%20Cloud-03C75A?style=for-the-badge&logo=naver&logoColor=white"/> |
| **DevOps** | <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/> |

## Experience

### AIDEN COMPANY
**백엔드, AWS 인프라** · 프리랜서 · 2026.08 ~ 현재<br/>
행사 사진 AI 서비스 **AIPICS**의 백엔드와 AWS 운영을 1인 담당 (2026.09 합류)

#### 실제 청구 기반 AWS 비용 절감 <sub>2026.10</sub>
- 서비스별 실제 청구 내역을 분석해, 서비스에 쓰지 않는 prod 리소스(인터페이스 엔드포인트, RDS Proxy 등)를 찾아냄
- Terraform plan으로 변경 범위를 확인하며 4단계로 나눠 정리하고, 단계마다 서비스 정상 응답 유지
- **월 AWS 비용을 대폭 절감**

#### 업로드 중 서버가 멈춘 원인 분석과 해결 <sub>2026.10</sub>
- 행사 당일 갤러리 지연과 서버 교체의 원인을, 이벤트 루프를 막는 동기 S3 호출로 특정
- 전용 스레드 풀과 동시 실행 제한으로 수정하고, 같은 사양 컨테이너에서 재현해 검증
- 누락된 썸네일을 복구하고, 같은 패턴을 통계 API에서도 찾아 수정, 재발 방지 코딩 규칙 추가

#### 결제 승인과 저장 사이 실패 보정 <sub>2026.11</sub>
- 토스 정기결제에서 승인 뒤 저장이 실패하면 돈만 빠지는 문제와 중복 과금 위험을 찾아냄
- 주문 선저장, 행 잠금·UNIQUE·Idempotency-Key, 매일 결제 보정 작업으로 해결
- 동시 실행에도 중복 승인이 없음을 DB 통합 테스트로 검증

#### 장애 분석 LLM 에이전트 <sub>2026.11</sub>
- 반복되는 장애를 규칙 분류 → RAG → 원인 분석 → 인용 기반 검증 → 테스트 선별로 추적하는 에이전트 구현
- 머지·배포는 코드로 막고 최종 판단은 사람이 승인하는 구조로 설계

#### 배포 자동화와 CI 복구 <sub>2026.09</sub>
- GitHub Actions와 OIDC로 머지만 하면 배포되는 자동 배포 구축
- 멈춰 있던 CI를 복구하고 테스트가 실제로 돌도록 정비

<br/>

### 네이버클라우드
**Cloud Platform Architect(CPA)** · 인턴 · 2024.11 ~ 2025.05

#### 서버 가용량 조회 도구 구축과 접근 제어
- 민간·금융·공공 원본 Excel을 매주 손으로 대조하던 업무를, 직접 제안해 웹 도구로 개발 (FastAPI, Pandas, React)
- 환경마다 다른 원본 형식을 함께 처리하는 파이프라인과 가용률 변화 대시보드 구현, 팀원 10명이 사용
- 외부 접근 사건 뒤 Network ACL, ACG로 접근 제어를 적용해 퇴사까지 재발 0건

#### 그 밖의 업무
- **Excel 필터링 앱** : 플랫폼별 서버 목록을 조건별로 뽑아 주는 Python 앱 개발
- **FIO 성능 프로토타입** : VM 성능 테스트 지표를 실시간 그래프로 보여 주는 프로토타입 제작
- **RHEL 정산** : 월별 사용량 정산과 보고서 작성
- **자원 분석** : 내부 계정의 자원 사용 추이와 이용 금액 분석
- **요금 조사** : AWS, GCP 등 경쟁 CSP의 유사 서버 사양과 요금 비교
- **운영 지원** : 내부 관리 도구 QA, 사용자 권한 검토, NCP 가이드 용어 번역

## Activities
- **디프만 19기** Server (2026.11 ~)
- **EN#** 세종대학교 중앙 학술 개발 동아리, 25년 멘토 (후배 6명 코드 리뷰)
- 2026 세종대 SW 해커톤 **우수상** (팀장)
- 2025 세종대학교 창업경진대회 **우수상** (ARCHICHECK)
- 정보처리기사 · SQLD · 네트워크관리사 2급

## Stats
<div align="center">
<a href="https://solved.ac/bellkite"><img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=bellkite" height="160"/></a>
<img src="https://streak-stats.demolab.com/?user=Jyeon324&hide_border=true&background=0D1117&ring=4F8BFF&fire=23D5AB&currStreakNum=4F8BFF&currStreakLabel=4F8BFF&sideNums=E6EDF3&sideLabels=8B949E&dates=8B949E&stroke=30363D&locale=ko" height="160"/>
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F8BFF,100:23D5AB&height=100&section=footer"/>
