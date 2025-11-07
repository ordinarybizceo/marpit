# 📦 Supabase 설정 가이드

이 가이드는 Marpit Slide Generator를 위한 Supabase 설정 방법을 단계별로 설명합니다.

## 1️⃣ Supabase 프로젝트 생성

### 1.1 회원가입 및 로그인
1. https://supabase.com 방문
2. "Start your project" 클릭
3. GitHub 계정으로 가입 (또는 이메일)

### 1.2 새 프로젝트 생성
1. Dashboard에서 "New Project" 클릭
2. 프로젝트 정보 입력:
   - **Name**: `marpit-generator` (또는 원하는 이름)
   - **Database Password**: 강력한 비밀번호 생성 (메모해두세요!)
   - **Region**: 가까운 지역 선택 (예: Northeast Asia - Seoul)
   - **Pricing Plan**: Free 선택

3. "Create new project" 클릭 (1-2분 소요)

## 2️⃣ API Keys 확인

프로젝트 생성 후:

1. 좌측 사이드바에서 **Settings** → **API** 클릭
2. 다음 정보 복사:
   - **Project URL**: `https://xxxxx.supabase.co`
   - **anon public key**: `eyJhbG...` (공개 키)
   - **service_role key**: `eyJhbG...` (비밀 키, 절대 노출 금지!)

이 정보를 `.env.local` 파일에 저장합니다.

## 3️⃣ 데이터베이스 테이블 생성

### 3.1 SQL Editor 열기
1. 좌측 사이드바에서 **SQL Editor** 클릭
2. "New query" 클릭

### 3.2 테이블 생성 쿼리 실행

다음 SQL을 복사해서 붙여넣고 "Run" 버튼 클릭:

\`\`\`sql
-- jobs 테이블 생성
CREATE TABLE IF NOT EXISTS jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'processing', 'completed', 'failed')),
  input_url TEXT,
  output_html_url TEXT,
  output_pdf_url TEXT,
  options JSONB DEFAULT '{}'::jsonb,
  error TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 성능 최적화를 위한 인덱스
CREATE INDEX IF NOT EXISTS idx_jobs_status ON jobs(status) WHERE status = 'pending';
CREATE INDEX IF NOT EXISTS idx_jobs_created ON jobs(created_at DESC);

-- Row Level Security (RLS) 비활성화 (간단한 MVP용)
ALTER TABLE jobs DISABLE ROW LEVEL SECURITY;
\`\`\`

✅ "Success. No rows returned" 메시지가 나오면 성공입니다!

### 3.3 테이블 확인

1. 좌측 사이드바에서 **Table Editor** 클릭
2. `jobs` 테이블이 보이는지 확인
3. 컬럼 목록 확인:
   - id (uuid)
   - status (text)
   - input_url (text)
   - output_html_url (text)
   - output_pdf_url (text)
   - options (jsonb)
   - error (text)
   - created_at (timestamptz)

## 4️⃣ Storage 버킷 생성

### 4.1 inputs 버킷 (입력 파일용)

1. 좌측 사이드바에서 **Storage** 클릭
2. "Create a new bucket" 클릭
3. 정보 입력:
   - **Name**: `inputs`
   - **Public bucket**: **체크 해제** (비공개)
   - **File size limit**: 10 MB
4. "Create bucket" 클릭

### 4.2 outputs 버킷 (출력 파일용)

1. "Create a new bucket" 클릭
2. 정보 입력:
   - **Name**: `outputs`
   - **Public bucket**: **체크 해제** (비공개)
   - **File size limit**: 50 MB
3. "Create bucket" 클릭

### 4.3 버킷 정책 설정

각 버킷을 클릭하고 "Policies" 탭에서:

**inputs 버킷 정책**:
\`\`\`sql
-- Service role로 모든 작업 허용
CREATE POLICY "Service role can do everything"
ON storage.objects FOR ALL
TO service_role
USING (bucket_id = 'inputs');
\`\`\`

**outputs 버킷 정책**:
\`\`\`sql
-- Service role로 모든 작업 허용
CREATE POLICY "Service role can do everything"
ON storage.objects FOR ALL
TO service_role
USING (bucket_id = 'outputs');
\`\`\`

> 💡 **참고**: 이 정책은 service_role key를 가진 서버만 파일에 접근할 수 있게 합니다.

## 5️⃣ 환경변수 설정

프로젝트 루트에 `.env.local` 파일 생성:

\`\`\`env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
\`\`\`

### 값 교체하기:
1. `NEXT_PUBLIC_SUPABASE_URL`: Settings → API → Project URL
2. `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Settings → API → anon public
3. `SUPABASE_SERVICE_KEY`: Settings → API → service_role

⚠️ **중요**: `.env.local` 파일은 Git에 커밋하지 마세요! (`.gitignore`에 이미 포함됨)

## 6️⃣ 테스트

### 6.1 로컬 테스트

\`\`\`bash
# 개발 서버 시작
npm run dev

# 새 터미널에서 연결 테스트
curl http://localhost:3000/api/process
\`\`\`

응답: `{"message":"No pending jobs"}` → ✅ 연결 성공!

### 6.2 Supabase Dashboard에서 확인

1. **Table Editor** → `jobs` 테이블
2. 파일을 업로드하면 여기에 레코드가 생깁니다

3. **Storage** → `inputs`, `outputs`
4. 업로드된 파일들을 여기서 확인할 수 있습니다

## 7️⃣ 보안 설정 (선택사항)

### RLS (Row Level Security) 활성화

나중에 사용자 인증을 추가할 때:

\`\`\`sql
-- RLS 활성화
ALTER TABLE jobs ENABLE ROW LEVEL SECURITY;

-- 자신의 작업만 볼 수 있도록
CREATE POLICY "Users can view own jobs"
ON jobs FOR SELECT
USING (auth.uid()::text = user_id);
\`\`\`

현재는 MVP이므로 RLS를 비활성화한 상태입니다.

## 🎉 완료!

이제 Supabase 설정이 완료되었습니다. 다음 단계:

1. ✅ 프로젝트 생성
2. ✅ API Keys 복사
3. ✅ `jobs` 테이블 생성
4. ✅ `inputs`, `outputs` 버킷 생성
5. ✅ 환경변수 설정
6. ✅ 연결 테스트

이제 `npm run dev`로 앱을 실행하고 첫 슬라이드를 만들어보세요!

## 🐛 문제 해결

### "Missing env.NEXT_PUBLIC_SUPABASE_URL"

- `.env.local` 파일이 프로젝트 루트에 있는지 확인
- 파일명이 정확한지 확인 (`.env` 아님, `.env.local`)
- 개발 서버 재시작: `npm run dev` 다시 실행

### "Failed to upload file"

- Storage 버킷이 생성되었는지 확인
- 버킷 이름이 `inputs`, `outputs`인지 확인 (정확히 일치해야 함)
- 버킷 정책이 설정되었는지 확인

### "Job not found"

- `jobs` 테이블이 생성되었는지 확인
- SQL Editor에서 `SELECT * FROM jobs;` 실행해보기

### "Connection refused"

- Supabase 프로젝트가 "Active" 상태인지 확인 (Dashboard 상단)
- Project URL이 올바른지 확인
- API Keys가 올바른지 확인

## 📚 추가 리소스

- [Supabase 공식 문서](https://supabase.com/docs)
- [Storage 가이드](https://supabase.com/docs/guides/storage)
- [SQL 참고서](https://www.postgresql.org/docs/)

## 💬 도움이 필요하신가요?

- [Supabase Discord](https://discord.supabase.com)
- [GitHub Issues](https://github.com/your-repo/issues)

---

다음: [배포 가이드](./DEPLOYMENT.md)
