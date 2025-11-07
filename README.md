# 🎯 Marpit Slide Generator

마크다운 파일을 아름다운 프레젠테이션 슬라이드로 변환하는 초간단 웹 애플리케이션입니다.

## ✨ 특징

- 📤 **간편한 업로드**: 드래그 앤 드롭으로 .md 파일 업로드
- 🎨 **다양한 테마**: Default, Gaia, Uncover 등 선택 가능
- 📊 **다중 포맷**: HTML과 PDF로 동시 변환
- ⚡ **실시간 진행상황**: 변환 상태를 실시간으로 확인
- 🔄 **자동 처리**: Vercel Cron으로 1분마다 자동 변환
- 💰 **무료**: Supabase와 Vercel 무료 티어 사용

## 🚀 빠른 시작

### 1. 사전 요구사항

- Node.js 18+ 설치
- [Supabase](https://supabase.com) 계정
- [Vercel](https://vercel.com) 계정 (배포용)

### 2. Supabase 설정

#### 2.1 프로젝트 생성
1. https://supabase.com 에서 새 프로젝트 생성
2. 프로젝트 설정에서 API URL과 키 복사

#### 2.2 데이터베이스 테이블 생성

SQL Editor에서 다음 쿼리 실행:

\`\`\`sql
-- jobs 테이블 생성
CREATE TABLE jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
  input_url TEXT,
  output_html_url TEXT,
  output_pdf_url TEXT,
  options JSONB DEFAULT '{}',
  error TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 인덱스 추가 (성능 최적화)
CREATE INDEX idx_jobs_status ON jobs(status) WHERE status = 'pending';
CREATE INDEX idx_jobs_created ON jobs(created_at DESC);
\`\`\`

#### 2.3 Storage 버킷 생성

Storage 섹션에서 2개의 버킷 생성:

1. **inputs** 버킷
   - Public: No (비공개)
   - File size limit: 10MB

2. **outputs** 버킷
   - Public: No (비공개)
   - File size limit: 50MB

### 3. 로컬 설치

\`\`\`bash
# 저장소 클론 (또는 프로젝트 폴더 이동)
cd marpit-generator

# 의존성 설치
npm install

# 환경변수 설정
cp .env.example .env.local
\`\`\`

`.env.local` 파일을 열어 Supabase 정보 입력:

\`\`\`env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key
\`\`\`

### 4. 개발 서버 실행

\`\`\`bash
npm run dev
\`\`\`

브라우저에서 http://localhost:3000 열기

> ⚠️ **중요**: 로컬에서는 Cron이 작동하지 않습니다. 
> 변환 테스트를 위해 수동으로 http://localhost:3000/api/process 를 호출하세요.

\`\`\`bash
# 새 터미널에서 실행
curl http://localhost:3000/api/process
\`\`\`

### 5. Vercel 배포

#### 5.1 GitHub 연동 (추천)

\`\`\`bash
# Git 초기화
git init
git add .
git commit -m "Initial commit"

# GitHub에 푸시
git remote add origin https://github.com/your-username/marpit-generator.git
git push -u origin main
\`\`\`

#### 5.2 Vercel에서 프로젝트 가져오기

1. https://vercel.com/new 에서 GitHub 저장소 선택
2. 환경변수 추가:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_KEY`
3. Deploy 클릭

#### 5.3 Cron Job 확인

배포 후 Settings → Cron Jobs에서 `/api/process`가 1분마다 실행되는지 확인

## 📖 사용법

### 1. 마크다운 파일 준비

예시 `slides.md`:

\`\`\`markdown
---
theme: gaia
---

# Welcome!

This is my first slide

---

## Slide 2

- Point 1
- Point 2
- Point 3

---

## Code Example

\`\`\`javascript
console.log('Hello, World!');
\`\`\`
\`\`\`

### 2. 웹에서 변환

1. 홈페이지에서 파일 선택
2. 테마 선택 (Default, Gaia, Uncover)
3. "변환하기" 버튼 클릭
4. 변환 완료 후 HTML 또는 PDF 다운로드

### 3. API로 변환 (선택사항)

\`\`\`bash
# 파일 업로드
curl -X POST https://your-app.vercel.app/api/convert \\
  -F "file=@slides.md" \\
  -F "theme=gaia"

# 응답: {"id":"job-uuid","status":"pending"}

# 상태 확인
curl https://your-app.vercel.app/api/jobs/job-uuid

# 다운로드 URL이 포함된 응답
\`\`\`

## 🎨 지원 테마

- **Default**: 깔끔하고 심플한 기본 테마
- **Gaia**: 모던하고 우아한 디자인
- **Uncover**: 미니멀한 프레젠테이션 스타일

## 🏗️ 아키텍처

\`\`\`
사용자
  ↓
Next.js App (Vercel)
  ├─ Pages: 업로드 폼, 결과 페이지
  ├─ API Routes:
  │   ├─ /api/convert (파일 업로드)
  │   ├─ /api/process (변환 실행, Cron)
  │   └─ /api/jobs/[id] (상태 조회)
  ↓
Supabase
  ├─ PostgreSQL: jobs 테이블
  └─ Storage: inputs, outputs 버킷
\`\`\`

## 🔧 기술 스택

- **Frontend**: Next.js 15, React 19, Tailwind CSS
- **Backend**: Next.js API Routes (서버리스)
- **Database**: Supabase PostgreSQL
- **Storage**: Supabase Storage
- **Conversion**: Marp Core, Puppeteer
- **Deployment**: Vercel (Cron Jobs)

## 📊 비용

완전 무료로 시작 가능:

| 서비스 | 무료 한도 | 예상 비용 |
|--------|-----------|-----------|
| **Vercel** | 100GB 대역폭, 100시간 실행 | $0/월 |
| **Supabase** | 500MB DB, 1GB Storage | $0/월 |
| **총계** | | **$0/월** |

트래픽 증가 시:
- Vercel Pro: $20/월 (더 긴 실행 시간, 우선 지원)
- Supabase Pro: $25/월 (더 많은 스토리지, 백업)

## 🐛 문제 해결

### "No pending jobs" 메시지가 계속 나옴

- Supabase에 jobs 테이블이 제대로 생성되었는지 확인
- 환경변수가 올바르게 설정되었는지 확인

### PDF 생성 실패

- Vercel의 서버리스 함수 실행 시간 제한 확인 (무료: 10초, Pro: 60초)
- 복잡한 슬라이드는 시간이 더 걸릴 수 있음

### 파일 업로드 실패

- 파일 크기가 10MB 이하인지 확인
- Supabase Storage 버킷이 생성되었는지 확인
- Storage 버킷의 권한 설정 확인

## 🚀 향후 계획

- [ ] 더 많은 테마 추가
- [ ] 커스텀 CSS 업로드
- [ ] PNG 이미지 슬라이드 생성
- [ ] 사용자 인증 및 히스토리
- [ ] 실시간 미리보기
- [ ] 협업 기능

## 📝 라이선스

MIT License

## 🤝 기여

이슈와 PR을 환영합니다!

## 📧 문의

질문이나 피드백이 있으시면 이슈를 열어주세요.

---

Made with ❤️ using Next.js and Supabase
# marpit
