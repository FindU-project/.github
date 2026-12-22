# FindU — AI 기반 캠퍼스 분실물·습득물 매칭 플랫폼

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> 캠퍼스 내 분실물과 습득물을 **이미지·텍스트 멀티모달 AI**로 자동 매칭해 주는 모바일 웹 서비스입니다.  
> 회원가입 없이 빠르게 게시물을 등록·관리하고, 유사도가 높은 반대 유형 게시물 TOP 5를 추천받아 카카오톡 오픈채팅으로 연결할 수 있습니다.

- **진행 기간:** 2026.11.16 ~ 2026.12.22
- **서비스 링크 (Vercel):** [https://findu-seven.vercel.app](https://findu-seven.vercel.app) *(모바일 화면 최적화)*
- **API 명세서 (Swagger):** [https://findu-be.onrender.com/docs](https://findu-be.onrender.com/docs) *(운영 모드 전환 시 비활성화)*
- **헬스체크:** [https://findu-be.onrender.com/api/health](https://findu-be.onrender.com/api/health)
- **디자인 (Figma):** [FindU 화면 디자인](https://www.figma.com/design/nlSnVkTvGUVYgWKbNZzlwi/GDGoC_%ED%86%A0%EC%9D%B4%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B82026?node-id=0-1&p=f)

---

## 1. 주요 화면

| 목록 (홈) | 등록 | AI 매칭 결과 | 상세 |
| :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/FindU-project/FindU-FE/main/docs/screenshots/home.png" width="180" alt="홈 목록 화면"> | <img src="https://raw.githubusercontent.com/FindU-project/FindU-FE/main/docs/screenshots/form.png" width="180" alt="분실물 등록 화면"> | <img src="https://raw.githubusercontent.com/FindU-project/FindU-FE/main/docs/screenshots/matches.png" width="180" alt="AI 매칭 결과 화면"> | <img src="https://raw.githubusercontent.com/FindU-project/FindU-FE/main/docs/screenshots/detail.png" width="180" alt="상세 화면"> |

<p align="center">
  <img src="https://raw.githubusercontent.com/FindU-project/FindU-FE/main/docs/findu-qr.png" width="120" alt="FindU 배포 사이트 QR 코드"><br/>
  <sub>모바일로 QR 스캔하여 바로 접속</sub>
</p>

---

## 2. 핵심 기능

- **분실물·습득물 등록 및 조회:** 유형(분실/습득), 카테고리 칩, 캠퍼스·건물(다중 선택) 필터, 키워드 검색 및 URL 쿼리스트링 기반 필터 상태 유지
- **멀티모달 AI 자동 매칭:** 한국어 CLIP 임베딩 기반 Image-to-Image·양방향 Text-to-Image 유사도와 메타데이터(카테고리·장소·시간)를 종합해 유사도 순 최대 TOP 5 추천
- **무이미지 매칭 & 양방향 역매칭:** 사진이 없는 분실물도 텍스트 설명만으로 매칭되며, 신규 글 등록 시 기존 반대 유형 게시물의 추천 목록에도 즉시 반영
- **비회원 기반 관리 & 보안:** 게시물별 비밀번호 검증으로 수정·삭제·반환 완료 처리 지원(반환 완료 시 타 게시물 추천에서 자동 제외), Supabase RLS·Rate Limiting(분당 30회) 적용
- **예외·지연 대응 UX:** 서버 절전(Cold Start) 안내, AI 분석 상태 자동 폴링 및 실패 시 재시도(`/ai/retry`), 입력값 검증·네트워크 오류 안내

---

## 3. 시스템 아키텍처

DB·스토리지(Supabase)를 외부로 분리한 무상태 백엔드 컨테이너가 AI 서버와 비동기(`BackgroundTasks`)로 통신하는 3티어 구조입니다.

```mermaid
flowchart LR
    User["사용자<br/>Mobile Web"] --> FE["FindU-FE<br/>React 19 · Vercel"]
    FE -->|REST API / Multipart| BE["FindU-BE<br/>FastAPI · Render Docker"]
    BE -->|SQLAlchemy / psycopg| DB[("Supabase PostgreSQL<br/>posts / embeddings / matches")]
    BE -->|REST API| Storage[("Supabase Storage<br/>Image Bucket")]
    BE -.->|"Async BackgroundTasks<br/>httpx / 30s timeout"| AI["FindU-AI<br/>FastAPI · Cloud Run<br/>/ai/embed, /ai/match"]
```

### AI 매칭 점수 구성 요약
- **임베딩 모델**: `clip-ko-b32-findu-v2` (Bingsu 한국어 CLIP B/32를 파인튜닝, 512차원, 이미지/텍스트 분리 임베딩)
  - 경찰청 데이터 기준 글→사진 검색 정확도(Top 5) 57% → 81%
- **가중치**: Image-to-Image 50% · Text-to-Image 20% · Category 15% · Location 10% · Time 5% (결측 항목 가중치 재분배)
- **추천 기준**: 이미지 비교 가능 후보 임계값 0.80 / Text-to-Image 전용 후보 0.70 / 최대 5개 추천 (세부 실험 결과 및 로직은 FindU-AI 레포 참고)

---

## 4. 레포지토리 및 기술 스택

자세한 API 명세, 디렉터리 구조, 로컬 실행 방법은 각 파트 레포지토리의 `README.md`에서 확인할 수 있습니다.

| 레포지토리 | 파트 | 주요 기술 스택 | 배포 환경 | 핵심 역할 |
| --- | --- | --- | --- | --- |
| [**FindU-FE**](https://github.com/FindU-project/FindU-FE) | Frontend | React 19, Vite 8, React Router 7, Axios, CSS Modules | Vercel | 모바일 웹 UI, 디자인 시스템 구현, 예외·지연 안내 |
| [**FindU-BE**](https://github.com/FindU-project/FindU-BE) | Backend | Python 3.12, FastAPI, SQLAlchemy, PostgreSQL, Supabase Storage, slowapi, Docker | Render | CRUD·보안 API, 비동기 AI 파이프라인, 양방향 추천 동기화 |
| [**FindU-AI**](https://github.com/FindU-project/FindU-AI) | AI | Python 3.11, FastAPI, Conda, Korean CLIP (`clip-vit-base-patch32-ko`) | Cloud Run | `/ai/embed` 임베딩 추출, `/ai/match` 필터링·유사도 계산 |

---

## 5. 팀원 및 역할

| 파트 | 담당자 | 주요 담당 업무 |
| --- | --- | --- |
| **PM / Design** | [@dgh0811] dgh0811@gmail.com | 서비스 기획, Figma 와이어프레임·Hi-Fi UI 및 디자인 시스템 구축 |
| **Frontend** | [@woohyun0901](https://github.com/woohyun0901) | 전체 화면 구현, 백엔드 API 연동, 예외 화면 처리, Vercel 배포 |
| **Backend** | [@seopx2](https://github.com/seopx2) | DB 설계, REST API·보안 구현, 비동기 AI 파이프라인·양방향 매칭, Docker/Render 배포 |
| **AI 1 (Embedding)** | [@YunjiOh0529](https://github.com/YunjiOh0529) | 한국어 CLIP 임베딩 모델 구축, `/ai/embed` API 및 모델 파인튜닝 |
| **AI 2 (Matching)** | [@yevinn7016](https://github.com/yevinn7016) | 매칭 필터링·가중치 점수화 로직, `/ai/match` API 및 성능 평가 |
