# AI 소셜 콘텐츠 자동 생성 워크플로우 (헬스 분할 루틴)

주제·대상 독자·톤앤매너 변수를 한 번 입력하면 **인스타그램·블로그·X(트위터)**용 맞춤 텍스트와 **대표 이미지**를 자동 생성해 **Notion 데이터베이스**에 저장하는 노코드 자동화 워크플로우입니다. 유료 결제 없이 무료 API와 기본 연동 모듈만으로 파이프라인을 구성했습니다.

## 프로젝트 정보
- **시나리오 이름:** `Integration Tools, Google Gemini AI, Notion` (Make `eu1.make.com`, 총 11개 모듈)
- **테스트 주제:** 초보자를 위한 헬스 분할 루틴과 회복 기본 원칙
- **대상 독자:** 헬스를 막 시작한 초보자(주 3~4회 운동 기준)
- **테스트 톤앤매너:** `전문적인`, `친근한` (동일 주제 기준 A/B 비교 실행)
- **Notion 공개 페이지:** https://fish-tax-971.notion.site/AI-43c8890d67fc805fbafff1a653be3964

## 사용 도구
| 구분 | 도구 / 모델 | 역할 |
| --- | --- | --- |
| 자동화 플랫폼 | **Make** (`eu1.make.com`) | 변수 입력, HTTP 호출, Router 3분기, 모듈 연동 및 수동 실행 |
| 텍스트 생성 AI | **Google Gemini AI** (`gemini-3.5-flash-lite`) | 공통 시스템 지침과 플랫폼별 형식·분량·톤 조건에 맞춘 본문 생성 |
| 이미지 생성 AI | **Cloudflare Workers AI** (`@cf/black-forest-labs/flux-1-schnell`) | HTTP POST 요청으로 대표 이미지 생성 (Base64 JPEG 응답, `steps: 4`) |
| 파일 저장·공유 | **Google Drive** (`Upload a File`, `Get a Share Link`) | Base64 문자열을 `대표이미지.jpg`로 변환 저장하고 외부 읽기 권한 부여 |
| 결과물 저장소 | **Notion** (`콘텐츠 결과물 DB`) | 제목·플랫폼·톤·글자수·대표이미지·생성일시·본문 통합 관리 |

## 워크플로우 요약
```text
[1] Tools (topic, audience, tone 변수 설정)
 → [12] HTTP POST (Cloudflare Workers AI: flux-1-schnell)
 → [13] Google Drive Upload a File (toBinary로 대표이미지.jpg 저장)
 → [14] Google Drive Get a Share Link (Anyone / Reader 권한 부여)
 → [3] Router (3개 플랫폼 병렬 분기)
     ├─ [6] Gemini AI (인스타그램) → [9] Notion DB 저장
     ├─ [7] Gemini AI (블로그)     → [10] Notion DB 저장
     └─ [8] Gemini AI (X/트위터)   → [11] Notion DB 저장

```

* **응답 분할 병합 처리:** `gemini-3.5-flash-lite`가 `Thought Signature`와 함께 `Parts[]` 배열을 여러 조각으로 나눠 반환할 때 Make의 기본 `Result` 값이 첫 조각만 가져오는 문제를 확인했습니다. 이에 `Notion 9·10·11` 모듈의 `본문`과 `글자수`에 `join(map(Candidates[].Content.Parts; text); emptystring)` 식을 적용해 전체 텍스트가 누락 없이 저장되도록 구성했습니다.
* **이미지 표시 정책:** Google Drive 외부 URL 특성상 Notion 표 셀에는 사진 썸네일 대신 `대표이미지.jpg` 파일 칩으로 표시되며, 클릭 시 원본 이미지가 정상 열람됩니다. 수동 재업로드는 자동화 취지에 맞지 않으므로 외부 호스팅 추가 없이 현재 자동 연동 구조를 유지했습니다.

## 최종 실행 검증 결과 (2026-12-21)

| 플랫폼 | `전문적인` 톤 글자수 | `친근한` 톤 글자수 (`Parts[]` 병합 후) | 비고 |
| --- | --- | --- | --- |
| 인스타그램 | 310자 | 273자 | 해시태그 10개 포함 전문 저장 확인 |
| 블로그 | 1,549자 | 1,562자 | 최소 700자 기준 충족, 마크다운 구조 생성 |
| X (트위터) | 149자 | 113자 | 260자 상한 이내 요약 게시물 생성 |

* `콘텐츠 결과물 DB`에 남아 있는 이전 테스트 행(`7자`, `21자`, `33자`, `102자` 등)은 `Parts[]` 병합 수정 전 실행 로그입니다.

## 재현 방법

1. Make 시나리오에서 `워크플로우내보내기.json`을 Blueprint로 가져옵니다.
2. `HTTP 12` 모듈의 `YOUR_ACCOUNT_ID`, `YOUR_API_TOKEN` 위치에 본인 Cloudflare Workers AI 계정 ID와 API 토큰을 입력합니다.
3. `Google Drive 13·14`, `Google Gemini AI 6·7·8`, `Notion 9·10·11` 모듈의 계정 연결, 저장 폴더(`Codyssey`), 대상 데이터베이스(`콘텐츠 결과물 DB`)를 본인 환경에 맞게 다시 지정합니다.
4. `Tools 1` 모듈에서 `topic`, `audience`, `tone`(`전문적인` 또는 `친근한`)을 설정합니다.
5. 주기 실행에 따른 크레딧 소모를 막기 위해 스케줄 스위치는 **Inactive**로 둔 채 하단 `Run once`로 수동 실행합니다.

## 폴더 구성

```text
.
├── README.md                  # 프로젝트 개요, 도구, 실행 방법
├── 워크플로우구조.png          # Make 전체 시나리오 구조 캡처
├── 워크플로우설명.md           # 모듈별 역할, DB 속성, 제약 및 설계 메모
├── 프롬프트템플릿.md           # 공통·플랫폼별 텍스트/이미지 프롬프트 및 수정 기록
├── 워크플로우내보내기.json     # 민감정보 마스킹된 Make Blueprint JSON
├── 코랩세션리포트.md           # 설계·검증 과정 및 트러블슈팅 리포트
└── 결과물/
    ├── 인스타그램.md           # 인스타그램 생성 본문
    ├── 블로그.md               # 블로그 생성 본문
    ├── X_트위터.md             # X 생성 본문
    ├── 대표이미지.png          # 생성된 대표 이미지
    └── 협업도구페이지.png      # Notion 페이지 및 콘텐츠 결과물 DB 화면

```

## 보안 및 개인정보 처리

* Blueprint JSON 업로드 전 Cloudflare `Account ID`와 `Bearer` 토큰을 `YOUR_ACCOUNT_ID`, `YOUR_API_KEY`으로 치환했습니다.
* 각 모듈 연결 라벨에 포함된 이름과 이메일 문자열은 `USER`, `USER_EMAIL`로 마스킹했습니다.
* Make 캔버스 캡처(`워크플로우구조.png`) 내 API 경로의 계정 ID와 Notion 캡처 내 계정 정보 노출 여부를 점검한 뒤 업로드합니다.