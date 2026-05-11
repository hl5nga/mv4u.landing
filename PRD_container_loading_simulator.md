# PRD: 컨테이너 적재 시뮬레이터 (Container Loading Simulator)

**버전**: 1.0  
**작성일**: 2026-05-11  
**프로젝트**: mv4u.landing — 컨테이너 적재 최적화 시뮬레이션 모듈

---

## 1. 개요 (Overview)

### 1.1 제품 목적
사용자가 화물(제품)의 사이즈와 수량을 입력하고, 컨테이너 규격을 지정하면
**몇 대의 컨테이너가 필요한지**, **적재 효율(%)**, **3D/2D 적재 도면**을
즉시 시뮬레이션하여 보여주는 웹 기반 서비스.

### 1.2 핵심 가치
| 현재 상황 | 개선 후 |
|---|---|
| 엑셀/수작업으로 컨테이너 수량 계산 | 자동 알고리즘 즉시 계산 |
| 적재 도면 없이 현장 의존 | 3D 시각화 + 단계별 적재 가이드 |
| 과적재/여유 공간 낭비 발생 | 효율 극대화 (목표 90%+) |

---

## 2. 사용자 정의 (Target Users)

| 사용자 | 역할 | 핵심 니즈 |
|---|---|---|
| 무역/물류 담당자 | 컨테이너 발주 결정 | "몇 개 컨테이너 필요한가?" |
| 창고 관리자 | 현장 적재 지시 | "어떤 순서로 어디에 싣나?" |
| 포워더 (Forwarder) | 운임 견적 | "공간 효율로 운임 최적화" |
| 수출입 기업 영업 | 고객 제안 | "시각적 자료로 고객 설득" |

---

## 3. 핵심 기능 요구사항 (Functional Requirements)

### 3.1 STEP 1 — 컨테이너 지정 (Container Setup)

#### 3.1.1 표준 컨테이너 프리셋
| 타입 | 내부 치수 (L × W × H) | 최대 중량 |
|---|---|---|
| 20ft Standard | 5,898 × 2,352 × 2,393 mm | 28,230 kg |
| 40ft Standard | 12,032 × 2,352 × 2,393 mm | 26,780 kg |
| 40ft High Cube | 12,032 × 2,352 × 2,698 mm | 26,460 kg |
| 20ft Reefer | 5,458 × 2,286 × 2,235 mm | 27,400 kg |
| 45ft High Cube | 13,556 × 2,352 × 2,698 mm | 27,600 kg |

#### 3.1.2 커스텀 컨테이너 입력
- 길이 / 너비 / 높이 (mm 또는 cm 단위 선택)
- 최대 허용 중량 (kg)
- 문 방향 지정 (전면 / 후면)

#### 3.1.3 복수 컨테이너 혼합
- 여러 컨테이너 타입을 동시에 지정 가능
  - 예: 20ft 2개 + 40ft 1개 조합 시뮬레이션

---

### 3.2 STEP 2 — 화물(제품) 입력 (Cargo Input)

#### 3.2.1 제품 항목 입력 필드
| 필드 | 설명 | 비고 |
|---|---|---|
| 품명 | 제품 이름/코드 | 텍스트 |
| 길이 × 너비 × 높이 | 박스 외부 치수 (mm) | 필수 |
| 중량 | 개당 무게 (kg) | 필수 |
| 수량 | 총 개수 | 필수 |
| 적재 방향 | 회전 허용 여부 (3축 / 1축 / 고정) | 선택 |
| 적층 허용 | 위에 다른 화물 적재 가능 여부 | 선택 |
| 최대 적층 높이 | 같은 품목 최대 몇 단까지 | 선택 |
| 색상 태그 | 3D 도면에서 품목 구분용 색상 | 선택 |

#### 3.2.2 다품목 지원
- 행 추가/삭제로 최대 **50개 품목** 동시 입력
- CSV/Excel 파일 업로드로 대량 입력 지원
- 품목 복사(Duplicate) 기능

#### 3.2.3 제약 조건 설정
- 무거운 화물 하단 우선 배치 (중량 규칙)
- 파손 주의 품목 상단 고정
- 품목별 그룹 지정 (같은 그룹은 동일 컨테이너)
- 온도 민감 화물 구분 표시

---

### 3.3 STEP 3 — 시뮬레이션 실행 (Simulation Engine)

#### 3.3.1 계산 알고리즘
- **3D Bin Packing Algorithm** 기반
- 1차: Guillotine Cut + Best Fit Decreasing (BFD)
- 2차: Column Generation 최적화 (반복 개선)
- 목표 효율: **85% 이상**

#### 3.3.2 계산 결과 출력
| 결과 항목 | 설명 |
|---|---|
| 필요 컨테이너 수 | "40ft 컨테이너 3대 필요" |
| 컨테이너별 적재 효율 (%) | 부피 효율 + 중량 효율 분리 표시 |
| 미적재 화물 목록 | 초과분 표시 |
| 총 화물 부피 / 컨테이너 총 부피 | 요약 통계 |
| 예상 적재 소요 시간 | 옵션 |

---

### 3.4 STEP 4 — 적재 도면 시각화 (Visualization)

#### 3.4.1 3D 인터랙티브 뷰
- WebGL 기반 3D 컨테이너 내부 렌더링
- 마우스로 회전 / 확대·축소 / 이동
- 컨테이너 외벽 투명도 조절 (와이어프레임 모드)
- 품목 클릭 시 상세 정보 표시 (품명, 위치, 치수)
- 컨테이너 전환 탭 (컨테이너 #1, #2, #3...)
- 품목별 색상 구분

#### 3.4.2 2D 평면도 뷰
- Top View (위에서 본 도면)
- Front View (정면 도면)
- Side View (측면 도면)
- 각 레이어(단)별 슬라이스 뷰

#### 3.4.3 단계별 적재 순서
- 화물을 넣는 순서를 Step-by-Step 애니메이션으로 표시
- "1번 박스 → 2번 박스 → ..." 텍스트 가이드 병행
- 현장 작업자용 출력 가능 형태

---

### 3.5 STEP 5 — 리포트 & 내보내기 (Export)

#### 3.5.1 리포트 내용
- 프로젝트 요약 (화물 총 수량, 컨테이너 수, 효율)
- 컨테이너별 적재 명세표
- 3D 스냅샷 이미지 (PNG)
- 단계별 적재 지시서 (텍스트)

#### 3.5.2 내보내기 포맷
| 포맷 | 용도 |
|---|---|
| PDF | 고객 제안용, 창고 지시서 |
| PNG/JPG | 3D 도면 이미지 |
| Excel/CSV | 적재 명세 데이터 |
| 공유 링크 | URL로 시뮬레이션 결과 공유 |

---

### 3.6 저장 & 관리 (Project Management)

- 시뮬레이션 프로젝트 저장 (Supabase)
- 프로젝트 목록 / 불러오기 / 복사
- 이름, 날짜, 고객사 태그로 관리
- 버전 히스토리 (수정 전/후 비교)

---

## 4. 비기능 요구사항 (Non-Functional Requirements)

| 항목 | 목표 |
|---|---|
| 계산 속도 | 50개 품목 기준 3초 이내 |
| 3D 렌더링 | 60fps 부드러운 회전/줌 |
| 브라우저 호환 | Chrome, Edge, Safari, Firefox 최신 버전 |
| 모바일 | 반응형 (결과 조회는 모바일 지원, 입력은 태블릿 이상 권장) |
| 보안 | 입력 데이터 암호화 전송 (HTTPS), 사용자별 데이터 격리 |

---

## 5. UI/UX 흐름 (User Flow)

```
[랜딩 페이지] → [시뮬레이터 시작]
     ↓
[STEP 1] 컨테이너 선택
  ├─ 표준 프리셋 선택 또는
  └─ 커스텀 치수 입력
     ↓
[STEP 2] 화물 입력
  ├─ 직접 입력 (행 추가)
  └─ CSV/Excel 업로드
     ↓
[실행] 시뮬레이션 버튼 클릭
  └─ 로딩 애니메이션 (계산 중...)
     ↓
[STEP 3] 결과 화면
  ├─ 좌측: 결과 요약 패널
  │   ├─ 필요 컨테이너 수
  │   ├─ 적재 효율 (%)
  │   └─ 품목별 통계
  └─ 우측: 3D 시각화 뷰
      ├─ 컨테이너 탭 전환
      ├─ 2D/3D 뷰 전환
      └─ 단계별 보기
     ↓
[STEP 4] 내보내기
  ├─ PDF 리포트
  ├─ 이미지 저장
  └─ 링크 공유
```

---

## 6. 화면 구성 (Screen Layout)

### 6.1 시뮬레이터 메인 레이아웃
```
┌─────────────────────────────────────────────────────┐
│  HEADER: 로고 + 프로젝트명 + 저장 버튼              │
├──────────────┬──────────────────────────────────────┤
│              │                                       │
│  LEFT PANEL  │         3D VIEWPORT                   │
│  (입력 패널) │   ┌─────────────────────────┐        │
│              │   │                         │        │
│ ■ 컨테이너   │   │   [Three.js 3D Canvas]  │        │
│ ■ 화물 목록  │   │                         │        │
│   + 행 추가  │   └─────────────────────────┘        │
│              │   [탭: #1컨테이너][#2컨테이너]        │
│ ─────────   │   [3D뷰][평면도][단계별]              │
│              ├──────────────────────────────────────┤
│ [시뮬레이션  │  RESULT PANEL                         │
│  실행] 버튼  │  컨테이너 3대 필요 | 효율 88.4%       │
└──────────────┴──────────────────────────────────────┘
```

---

## 7. 기술 스택 추천 (Technology Stack)

### 7.1 Frontend

| 영역 | 기술 | 이유 |
|---|---|---|
| 기본 프레임워크 | **React 18 + TypeScript** | 현재 프로젝트 기반 유지 |
| 빌드 도구 | **Vite** | 현재 프로젝트 기반 유지 |
| 스타일링 | **Tailwind CSS** | 현재 프로젝트 기반 유지 |
| **3D 렌더링** | **@react-three/fiber + @react-three/drei** | Three.js의 React 래퍼, 선언적 3D 구현 |
| **3D 물리/뷰** | **Three.js** | WebGL 기반 고성능 3D 렌더링 |
| 2D 도면 | **Konva.js (react-konva)** | Canvas 기반 2D 평면도 |
| 상태 관리 | **Zustand** | 경량, 심플한 전역 상태 |
| 폼 관리 | **React Hook Form** | 화물 입력 폼 최적화 |
| 테이블 입력 | **TanStack Table** | 다품목 편집 테이블 |
| 파일 파싱 | **xlsx (SheetJS)** | Excel/CSV 업로드 파싱 |
| PDF 생성 | **@react-pdf/renderer** | 리포트 PDF 내보내기 |
| 차트 | **Recharts** | 효율 통계 차트 |

### 7.2 알고리즘 (Packing Algorithm)

| 방식 | 기술 | 설명 |
|---|---|---|
| **1차 선택** | **순수 TypeScript 구현** | 3D Bin Packing (BFD 변형) |
| **고도화 옵션** | **Web Worker** | 메인 스레드 블로킹 방지 |
| **외부 라이브러리** | `binpackingjs` 또는 `3d-bin-packing` | 초기 MVP용 참고 |

**직접 구현 알고리즘 (권장)**:
```
1. Extreme Point Algorithm
   - 컨테이너에 박스 배치 후 새로운 "극점" 생성
   - 다음 박스는 극점 중 Best Fit으로 배치

2. Layer-based Packing
   - 바닥부터 레이어(층) 단위로 채움
   - 각 레이어에서 2D 기욤틴 알고리즘 적용

3. 회전 최적화
   - 6가지 회전 경우의 수 탐색
   - 사용자 설정 제약 반영
```

### 7.3 Backend

| 영역 | 기술 | 이유 |
|---|---|---|
| DB / Auth | **Supabase** | 현재 프로젝트 연동, BaaS |
| 테이블 구조 | PostgreSQL | 프로젝트, 컨테이너, 화물 저장 |
| 파일 저장 | **Supabase Storage** | 3D 스냅샷 이미지 저장 |
| **계산 오프로드** | **Supabase Edge Functions** | 무거운 알고리즘 서버 실행 옵션 |

### 7.4 DB 스키마 (Supabase)

```sql
-- 시뮬레이션 프로젝트
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users,
  name TEXT,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- 컨테이너 설정
CREATE TABLE containers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  type TEXT,           -- '20ft', '40ft', 'custom'
  length_mm INTEGER,
  width_mm INTEGER,
  height_mm INTEGER,
  max_weight_kg NUMERIC,
  quantity INTEGER DEFAULT 1
);

-- 화물 품목
CREATE TABLE cargo_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  name TEXT,
  length_mm INTEGER,
  width_mm INTEGER,
  height_mm INTEGER,
  weight_kg NUMERIC,
  quantity INTEGER,
  stackable BOOLEAN DEFAULT true,
  rotation_allowed TEXT DEFAULT 'all',  -- 'all', 'horizontal', 'none'
  color TEXT
);

-- 시뮬레이션 결과
CREATE TABLE simulation_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  project_id UUID REFERENCES projects(id),
  containers_needed INTEGER,
  efficiency_volume NUMERIC,    -- 부피 효율 %
  efficiency_weight NUMERIC,    -- 중량 효율 %
  result_json JSONB,            -- 전체 적재 좌표 데이터
  snapshot_url TEXT,            -- 3D 스냅샷 이미지 URL
  created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## 8. 개발 마일스톤 (Development Milestones)

### Phase 1: MVP (4~5주)
- [ ] 컨테이너 선택 UI (표준 프리셋)
- [ ] 화물 입력 테이블 (다품목)
- [ ] 기본 3D Bin Packing 알고리즘 구현
- [ ] 결과: 컨테이너 수 + 효율 % 표시
- [ ] Three.js 3D 기본 시각화 (박스 배치)

### Phase 2: 시각화 고도화 (3~4주)
- [ ] 3D 인터랙티브 뷰 (회전/줌/클릭)
- [ ] 2D 평면도 (Top/Front/Side)
- [ ] 단계별 적재 순서 애니메이션
- [ ] 컨테이너 탭 전환

### Phase 3: 입출력 확장 (2~3주)
- [ ] CSV/Excel 파일 업로드
- [ ] PDF 리포트 생성
- [ ] PNG 이미지 내보내기
- [ ] 공유 링크 기능

### Phase 4: 저장 & 계정 (2주)
- [ ] Supabase 로그인 연동
- [ ] 프로젝트 저장/불러오기
- [ ] 히스토리 관리

---

## 9. 경쟁 제품 비교 (Benchmarking)

| 기능 | LoadMaster | EasyCargo | CargoMatrix | **우리 제품** |
|---|---|---|---|---|
| 3D 시각화 | O | O | O | **O** |
| 다품목 입력 | O | O | O | **O** |
| 컨테이너 효율 % | O | O | O | **O** |
| Excel 업로드 | O | O | O | **O** |
| PDF 리포트 | O | O | O | **O** |
| 웹 기반 | O | O | O | **O** |
| 한국어 UI | X | X | X | **O** |
| 무료 기본 플랜 | 제한적 | 10일 | X | **O (검토)** |
| 커스텀 컨테이너 | O | O | O | **O** |
| AI 최적화 | X | X | O | **Phase 5** |

---

## 10. 성공 지표 (KPI)

| 지표 | 목표 |
|---|---|
| 평균 적재 효율 | 85% 이상 |
| 계산 응답 시간 | 3초 이내 (50품목 기준) |
| 시뮬레이션 완료율 | 70% 이상 (이탈 없이 완료) |
| PDF 다운로드율 | 세션당 40% 이상 |
| 재방문율 | 월 30% 이상 |

---

## 11. 기술 리스크 & 완화 방안

| 리스크 | 가능성 | 완화 방안 |
|---|---|---|
| 3D 알고리즘 정확도 낮음 | 중 | 기존 오픈소스 알고리즘 참조 + 단위 테스트 |
| 대용량 화물 계산 느림 | 중 | Web Worker로 비동기 처리 |
| Three.js 모바일 성능 | 중 | 모바일은 2D 뷰 우선 제공 |
| 사용자 입력 오류 | 낮 | 입력 유효성 검사 + 실시간 피드백 |

---

*이 PRD는 기획 단계 문서로, 개발 진행에 따라 업데이트됩니다.*
