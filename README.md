
# 심봤다 (Simbwatta)

### 경도인지장애 환자를 위한 AI 기반 인지 훈련 및 멀티모달 평가 플랫폼

경도인지장애(Mild Cognitive Impairment, MCI) 환자를 대상으로
LLM 기반 음성 대화형 인지 훈련과 음성·MRI 분석 기능을 제공하는
AI 헬스케어 서비스입니다.

환자, 보호자, 의료진의 역할에 따른 사용자 인터페이스를 제공하며,
인지 훈련과 평가 결과를 하나의 플랫폼에서 관리할 수 있도록 설계했습니다.

## Project Presentation

[![심봤다 프로젝트 최종 발표 영상](https://img.youtube.com/vi/I7LDGgOS_LU/hqdefault.jpg)](https://www.youtube.com/watch?v=I7LDGgOS_LU)

[YouTube에서 최종 발표 영상 시청하기](https://www.youtube.com/watch?v=I7LDGgOS_LU)

---

## 1. Project Overview

### 개발 배경

- 경도인지장애 환자의 지속적인 인지 훈련 지원
- 고령층의 서비스 접근성을 고려한 음성 중심 인터페이스
- 환자 상태를 반영한 개인화된 인지 훈련
- 환자, 보호자, 의료진 간 평가 결과 및 훈련 이력 공유

### 개발 목표

- LLM 기반 대화형 인지 훈련 서비스 구현
- 환자 상태 및 대화 맥락을 반영한 응답 생성
- 음성 및 MRI 분석 파이프라인의 서비스 통합
- 사용자 역할에 따른 맞춤형 인터페이스 제공

---

## 2. My Role & Contributions

**팀장 | 서비스 기획 | LLM 챗봇 개발 | 프론트엔드 개발**

| 담당 영역 | 주요 업무 |
| --- | --- |
| 서비스 기획 | 서비스 요구사항 정의 및 사용자별 기능 설계 |
| 프로젝트 관리 | 팀원 간 업무 조율 및 프로젝트 진행 관리 |
| UI/UX | 환자, 보호자, 의료진별 사용자 인터페이스 설계 |
| Frontend | Vue 기반 서비스 화면 및 사용자 인터랙션 구현 |
| LLM | 대화형 인지 훈련 챗봇 개발 |
| Prompt Engineering | 인지 훈련 목적에 따른 프롬프트 설계 |
| Context Engineering | 환자 상태 및 대화 맥락을 활용한 응답 구조 설계 |
| STT/TTS | 음성 인식 및 음성 응답 인터페이스 구현 |

---

## 3. Core Features

### 3.1 LLM 기반 인지 훈련 챗봇

경도인지장애 환자가 자연스러운 대화를 통해
인지 훈련에 참여할 수 있도록 LLM 기반 챗봇을 구현했습니다.

- 인지 훈련 목적에 따른 프롬프트 구성
- 환자 상태를 고려한 질문 및 응답 생성
- 이전 대화 기록을 활용한 대화 맥락 유지
- 고령층을 고려한 짧고 명확한 한국어 응답

### 3.2 Context Engineering

고정된 시스템 프롬프트뿐만 아니라 환자 상태,
훈련 목적 및 이전 대화 기록을 LLM에 전달하는 구조를 적용했습니다.

```mermaid
flowchart TD
    A[System Prompt] --> E[Context Construction]
    B[Training Objective] --> E
    C[Patient Context] --> E
    D[Conversation History] --> E
    E --> F[LLM API]
    G[User Input] --> F
    F --> H[Personalized Response]
```

- 시스템 프롬프트와 훈련 유형별 프롬프트 분리
- 환자 상태 및 분석 결과 기반 컨텍스트 구성
- 최근 대화 기록을 활용한 응답 생성
- 권장 훈련 정보를 반영한 질문 구성

### 3.3 Voice Interaction

고령층의 사용 편의성을 고려하여 텍스트 입력 대신
음성으로 대화할 수 있는 인터페이스를 구현했습니다.

```mermaid
flowchart LR
    A[User Voice] --> B[STT]
    B --> C[LLM]
    C --> D[TTS]
    D --> E[Voice Response]
```

- Web Speech API 기반 음성 인식 및 음성 합성
- 음성 인식 실패에 대한 재시도 처리
- 무음 감지 및 발화 종료 처리
- 음성 대화 세션 및 상태 관리
- MediaRecorder 기반 음성 녹음

### 3.4 Role-Based UI/UX

사용자 역할에 따라 필요한 기능과 정보가 다르다는 점을
고려하여 인터페이스를 구성했습니다.

| 사용자 | 주요 기능 |
| --- | --- |
| 환자 | 음성 기반 인지 훈련 및 훈련 이력 확인 |
| 보호자 | 환자 상태 및 훈련 기록 확인 |
| 의료진 | 환자 관리 및 평가 결과 확인 |

### 3.5 Multimodal Assessment

팀 프로젝트의 통합 평가 기능으로 음성 및 MRI 분석
파이프라인을 구축했습니다.

- 음성 특징 추출 및 모델 추론
- SHAP 기반 음성 분석 결과 해석
- MRI 영상 전처리 및 모델 추론
- Grad-CAM 및 ROI 기반 MRI 분석 결과 시각화

---

## 4. Tech Stack

### Personal Contribution

| Category | Technology |
| --- | --- |
| Frontend | Vue.js, JavaScript, TypeScript |
| State Management | Pinia |
| LLM | OpenAI API |
| AI Engineering | Prompt Engineering, Context Engineering |
| Voice | Web Speech API, MediaRecorder |

### Project Infrastructure

| Category | Technology |
| --- | --- |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Task Queue | Celery, Redis |
| Object Storage | MinIO |
| Deployment | Docker, Nginx, Raspberry Pi 5 |
| Explainable AI | SHAP, Grad-CAM |

---

## 5. System Architecture

다음은 팀 프로젝트 전체의 시스템 구성입니다.

```mermaid
flowchart TD
    A[Patient / Caregiver / Doctor] --> B[Vue Frontend]
    B --> C[FastAPI]
    C --> D[LLM API]
    C --> E[PostgreSQL]
    C --> F[Redis]
    F --> G[Celery Worker]
    G --> H[Voice Analysis]
    G --> I[MRI Analysis]
    H --> J[MinIO]
    I --> J
    G --> E
```

---

## 6. Repository Structure

```text
Oracle_Simbwatta/
├── frontend/       # Vue 기반 프론트엔드
├── src/
│   ├── app/        # FastAPI 및 LLM 서비스
│   └── worker/     # 음성 및 MRI 분석 파이프라인
├── docker/         # Docker 실행 환경
├── migrations/     # 데이터베이스 마이그레이션
├── scripts/        # 운영 및 배포 스크립트
└── TECHNICAL_DOCUMENTATION.md  # 상세 기술 문서
```

### Related Source Code

| 기능 | 소스코드 |
| --- | --- |
| LLM 서비스 | [llm.py](src/app/llm.py) |
| 대화 세션 관리 | [llm_session.py](src/app/routers/llm_session.py) |
| 음성 인터페이스 | [useVoiceSession.ts](frontend/src/composables/useVoiceSession.ts) |
| 챗봇 화면 | [ChatPage.vue](frontend/src/pages/ChatPage.vue) |
| 프론트엔드 | [frontend](frontend/) |

---

## 7. Technical Documentation

시스템 아키텍처, 음성 및 MRI 분석 파이프라인,
실행 환경과 배포 방법에 관한 상세 내용은 아래 문서에서
확인할 수 있습니다.

[Technical Documentation](TECHNICAL_DOCUMENTATION.md)

---

## 8. Disclaimer

본 프로젝트는 교육 및 연구 목적으로 개발된 프로토타입입니다.
의학적 진단이나 전문적인 의료 행위를 대체하지 않습니다.

---

<sub>※ 시연용 버전으로, 일부 API는 요청 파라미터 기반으로 사용자를 식별합니다. 실서비스 전환 시 전 API에 토큰 기반 권한 검증을 적용할 예정입니다. 배포 서버는 현재 운영을 종료했습니다.</sub>
