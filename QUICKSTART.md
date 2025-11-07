# ⚡ 5분 빠른 시작 가이드

이 가이드를 따라하면 5-10분 안에 Marpit Slide Generator를 실행할 수 있습니다!

## ✅ 체크리스트

### 1단계: Supabase 설정 (3분)

- [ ] https://supabase.com 에서 새 프로젝트 생성
- [ ] SQL Editor에서 테이블 생성 쿼리 실행 (아래 참조)
- [ ] Storage에서 `inputs`와 `outputs` 버킷 생성
- [ ] Settings → API에서 키 복사

<details>
<summary>📋 테이블 생성 SQL (클릭해서 보기)</summary>

\`\`\`sql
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

CREATE INDEX idx_jobs_status ON jobs(status) WHERE status = 'pending';
CREATE INDEX idx_jobs_created ON jobs(created_at DESC);

ALTER TABLE jobs DISABLE ROW LEVEL SECURITY;
\`\`\`
</details>

### 2단계: 로컬 설정 (2분)

\`\`\`bash
# 의존성 설치
npm install

# 환경변수 파일 생성
cp .env.example .env.local
\`\`\`

- [ ] `.env.local` 파일을 열어서 Supabase 정보 입력:

\`\`\`env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key
\`\`\`

### 3단계: 실행 (1분)

\`\`\`bash
# 개발 서버 시작
npm run dev
\`\`\`

- [ ] 브라우저에서 http://localhost:3000 열기
- [ ] `example-slides.md` 파일 업로드 테스트

### 4단계: 변환 테스트

**중요**: 로컬 개발 환경에서는 Cron이 작동하지 않으므로, 수동으로 변환을 트리거해야 합니다.

\`\`\`bash
# 새 터미널 창에서 실행
curl http://localhost:3000/api/process
\`\`\`

- [ ] 파일 업로드 후 위 명령어 실행
- [ ] 결과 페이지에서 "완료!" 확인
- [ ] HTML/PDF 다운로드 테스트

## 🚀 배포 (선택사항)

### Vercel에 배포하기

1. GitHub에 코드 푸시:
   \`\`\`bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/your-username/marpit-generator.git
   git push -u origin main
   \`\`\`

2. https://vercel.com/new 에서 저장소 선택

3. 환경변수 3개 추가:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_KEY`

4. Deploy 클릭!

배포 후에는 Vercel Cron이 자동으로 1분마다 `/api/process`를 호출합니다. 수동 트리거가 필요 없습니다!

## 🎯 테스트 체크리스트

완벽한 설정을 확인하세요:

- [ ] 홈페이지가 정상적으로 로드됨
- [ ] 파일 업로드가 작동함
- [ ] 테마 선택이 작동함
- [ ] 변환 버튼 클릭 시 결과 페이지로 이동
- [ ] 상태가 "pending" → "processing" → "completed"로 변경
- [ ] HTML 다운로드가 작동함
- [ ] PDF 다운로드가 작동함
- [ ] 다운로드한 HTML을 브라우저에서 열 수 있음
- [ ] 다운로드한 PDF를 뷰어에서 열 수 있음

## 🐛 자주 발생하는 문제

### "Missing env.NEXT_PUBLIC_SUPABASE_URL"
→ `.env.local` 파일이 프로젝트 루트에 있는지 확인하고 서버 재시작

### "No pending jobs" 계속 나옴
→ Supabase에서 jobs 테이블이 생성되었는지 확인

### PDF가 생성되지 않음
→ Puppeteer와 Chromium이 설치되었는지 확인: `npm list puppeteer-core @sparticuz/chromium`

### 파일 업로드 실패
→ Supabase Storage 버킷(`inputs`, `outputs`)이 생성되었는지 확인

## 📚 다음 단계

모든 것이 작동하면:

1. [README.md](./README.md) - 전체 문서 읽기
2. [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) - 상세한 Supabase 가이드
3. `example-slides.md` - 예시 마크다운 파일 참고
4. 나만의 슬라이드 만들기!

## 💬 도움이 필요하신가요?

문제가 있으면 GitHub Issues에 올려주세요!

---

**축하합니다! 🎉**

이제 Marpit Slide Generator를 사용할 준비가 되었습니다.
마크다운 파일을 업로드하고 아름다운 슬라이드를 만들어보세요!
