# 📁 프로젝트 구조

Marpit Slide Generator의 파일 구조와 각 파일의 역할을 설명합니다.

## 디렉토리 트리

\`\`\`
marpit-generator/
├── app/                          # Next.js App Router
│   ├── api/                      # API Routes (백엔드)
│   │   ├── convert/
│   │   │   └── route.ts         # POST /api/convert - 파일 업로드
│   │   ├── process/
│   │   │   └── route.ts         # GET /api/process - 변환 실행 (Cron)
│   │   └── jobs/
│   │       └── [id]/
│   │           └── route.ts     # GET /api/jobs/[id] - 상태 확인
│   ├── results/
│   │   └── [id]/
│   │       └── page.tsx         # 결과 페이지 (다운로드)
│   ├── layout.tsx               # 루트 레이아웃 (HTML 구조)
│   ├── page.tsx                 # 홈페이지 (업로드 폼)
│   └── globals.css              # Tailwind CSS
│
├── lib/                          # 공통 라이브러리
│   ├── supabase.ts              # Supabase 클라이언트 설정
│   └── types.ts                 # TypeScript 타입 정의
│
├── .env.example                 # 환경변수 템플릿
├── .env.local                   # 환경변수 (Git 제외)
├── .gitignore                   # Git 무시 파일
├── example-slides.md            # 예시 마크다운 파일
├── next.config.js               # Next.js 설정
├── package.json                 # NPM 의존성
├── postcss.config.js            # PostCSS 설정
├── PROJECT_STRUCTURE.md         # 이 파일
├── QUICKSTART.md                # 5분 빠른 시작 가이드
├── README.md                    # 메인 문서
├── SUPABASE_SETUP.md            # Supabase 설정 가이드
├── tailwind.config.ts           # Tailwind CSS 설정
├── tsconfig.json                # TypeScript 설정
└── vercel.json                  # Vercel Cron 설정
\`\`\`

## 파일별 상세 설명

### 🎨 프론트엔드 (app/)

#### `app/page.tsx`
- **역할**: 메인 홈페이지
- **기능**:
  - 파일 드래그 앤 드롭 / 선택
  - 테마 선택 (Default, Gaia, Uncover)
  - 파일 유효성 검사 (확장자, 크기)
  - `/api/convert` 호출하여 업로드
  - 결과 페이지로 리다이렉트

#### `app/results/[id]/page.tsx`
- **역할**: 변환 결과 페이지
- **기능**:
  - 2초마다 `/api/jobs/[id]` 폴링
  - 실시간 상태 업데이트 (pending → processing → completed)
  - 완료 시 HTML/PDF 다운로드 버튼 표시
  - 에러 발생 시 에러 메시지 표시

#### `app/layout.tsx`
- **역할**: 전체 앱 레이아웃
- **기능**:
  - HTML 구조 (`<html>`, `<body>`)
  - 메타데이터 (제목, 설명)
  - Tailwind CSS 로드

#### `app/globals.css`
- **역할**: 글로벌 스타일
- **내용**: Tailwind CSS 임포트

### ⚙️ 백엔드 API (app/api/)

#### `app/api/convert/route.ts`
- **엔드포인트**: `POST /api/convert`
- **역할**: 파일 업로드 및 Job 생성
- **플로우**:
  1. FormData에서 파일과 테마 추출
  2. 파일 유효성 검사 (확장자, 크기)
  3. Supabase Storage (`inputs` 버킷)에 업로드
  4. `jobs` 테이블에 레코드 생성 (status: pending)
  5. Job ID 반환
- **응답**: `{ id: "uuid", status: "pending" }`

#### `app/api/process/route.ts`
- **엔드포인트**: `GET /api/process`
- **역할**: 변환 처리 워커 (Vercel Cron이 호출)
- **플로우**:
  1. `jobs` 테이블에서 status='pending' 작업 1개 조회
  2. status를 'processing'으로 업데이트
  3. Supabase Storage에서 입력 파일 다운로드
  4. Marp Core로 HTML 생성
  5. Puppeteer로 PDF 생성
  6. HTML, PDF를 `outputs` 버킷에 업로드
  7. Job status를 'completed'로 업데이트 (또는 에러 시 'failed')
- **Cron**: `vercel.json`에서 1분마다 실행 설정

#### `app/api/jobs/[id]/route.ts`
- **엔드포인트**: `GET /api/jobs/:id`
- **역할**: Job 상태 조회
- **플로우**:
  1. `jobs` 테이블에서 해당 ID 조회
  2. status가 'completed'이면 Signed URL 생성 (1시간 유효)
  3. Job 정보 + 다운로드 URL 반환
- **응답**:
  \`\`\`json
  {
    "id": "uuid",
    "status": "completed",
    "downloads": {
      "html": "https://...",
      "pdf": "https://..."
    }
  }
  \`\`\`

### 📚 라이브러리 (lib/)

#### `lib/supabase.ts`
- **역할**: Supabase 클라이언트 초기화
- **함수**:
  - `supabase`: 클라이언트 사이드용 (anon key)
  - `getServiceClient()`: 서버 사이드용 (service key)
- **환경변수**:
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
  - `SUPABASE_SERVICE_KEY`

#### `lib/types.ts`
- **역할**: TypeScript 타입 정의
- **타입**:
  - `JobStatus`: 'pending' | 'processing' | 'completed' | 'failed'
  - `Job`: 데이터베이스 jobs 테이블 스키마
  - `JobResponse`: API 응답 타입

### ⚙️ 설정 파일

#### `vercel.json`
- **역할**: Vercel Cron 설정
- **내용**:
  \`\`\`json
  {
    "crons": [{
      "path": "/api/process",
      "schedule": "* * * * *"  // 매분마다 실행
    }]
  }
  \`\`\`

#### `next.config.js`
- **역할**: Next.js 설정
- **주요 설정**:
  - `bodySizeLimit: '10mb'` - 파일 업로드 크기 제한

#### `tailwind.config.ts`
- **역할**: Tailwind CSS 설정
- **내용**: 기본 설정 (app/, components/ 디렉토리 스캔)

#### `tsconfig.json`
- **역할**: TypeScript 설정
- **주요 설정**:
  - `paths: { "@/*": ["./*"] }` - 절대 경로 임포트

#### `package.json`
- **역할**: NPM 의존성 및 스크립트
- **주요 의존성**:
  - `next`, `react`, `react-dom` - 프레임워크
  - `@supabase/supabase-js` - Supabase 클라이언트
  - `@marp-team/marp-core` - Markdown → HTML 변환
  - `puppeteer-core`, `@sparticuz/chromium` - HTML → PDF 변환

## 데이터 플로우

\`\`\`
1. 사용자가 파일 업로드 (page.tsx)
   ↓
2. POST /api/convert
   - Supabase Storage에 업로드
   - jobs 테이블에 레코드 생성
   ↓
3. 결과 페이지로 리다이렉트 (results/[id]/page.tsx)
   ↓
4. 2초마다 GET /api/jobs/[id] 폴링
   ↓
5. Vercel Cron이 1분마다 GET /api/process 호출
   - pending 작업 찾기
   - Marp + Puppeteer로 변환
   - outputs 버킷에 업로드
   - status를 'completed'로 업데이트
   ↓
6. 폴링이 'completed' 감지
   ↓
7. 다운로드 버튼 표시 (Signed URL)
\`\`\`

## 환경변수

\`\`\`env
# .env.local (Git에 커밋하지 마세요!)

# Supabase 프로젝트 URL
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co

# Supabase 공개 키 (클라이언트에서 안전)
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbG...

# Supabase 서비스 키 (서버 전용, 절대 노출 금지!)
SUPABASE_SERVICE_KEY=eyJhbG...
\`\`\`

## 개발 워크플로우

1. **로컬 개발**:
   \`\`\`bash
   npm run dev
   # → http://localhost:3000
   \`\`\`

2. **변환 테스트** (로컬에서 Cron이 없으므로):
   \`\`\`bash
   curl http://localhost:3000/api/process
   \`\`\`

3. **타입 체크**:
   \`\`\`bash
   npx tsc --noEmit
   \`\`\`

4. **린트**:
   \`\`\`bash
   npm run lint
   \`\`\`

5. **프로덕션 빌드**:
   \`\`\`bash
   npm run build
   npm start
   \`\`\`

## Supabase 스키마

### `jobs` 테이블

| 컬럼 | 타입 | 설명 |
|------|------|------|
| id | UUID | Primary Key |
| status | TEXT | pending, processing, completed, failed |
| input_url | TEXT | inputs 버킷의 파일 경로 |
| output_html_url | TEXT | outputs 버킷의 HTML 경로 |
| output_pdf_url | TEXT | outputs 버킷의 PDF 경로 |
| options | JSONB | { theme, formats } |
| error | TEXT | 에러 메시지 (실패 시) |
| created_at | TIMESTAMPTZ | 생성 시간 |

### Storage 버킷

- **inputs**: 사용자가 업로드한 .md 파일
- **outputs**: 생성된 HTML, PDF 파일

## 확장 계획

향후 추가할 기능:

1. **인증**: Supabase Auth로 사용자 로그인
2. **히스토리**: 사용자별 작업 목록
3. **커스텀 테마**: CSS 업로드 기능
4. **PNG 생성**: 슬라이드별 이미지
5. **미리보기**: iframe으로 HTML 미리보기
6. **공유**: 링크 공유 기능

## 📖 더 읽을거리

- [Next.js 공식 문서](https://nextjs.org/docs)
- [Supabase 공식 문서](https://supabase.com/docs)
- [Marp 공식 문서](https://marpit.marp.app/)
- [Vercel Cron Jobs](https://vercel.com/docs/cron-jobs)

---

궁금한 점이 있으면 GitHub Issues에 올려주세요!
