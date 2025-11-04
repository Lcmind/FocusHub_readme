# 🎯 Focus Hub - 기능 추가 후 개발중 

**초소규모 스터디/모임을 위한 올인원 생산성 도구**

Focus Hub는 3~10명의 소규모 팀을 위한 협업 플랫폼입니다. 안건 관리, 투표, 과제 추적, 정산까지 한 곳에서 해결하세요.

## ✨ 주요 기능

### 📋 **안건 관리 (Proposals)**
- 안건 제안 및 토론
- 좋아요(👍)와 댓글로 의견 수렴
- 관리자 승인으로 공식 안건 확정
- 태그와 첨부 링크 지원

### 🗳️ **투표 시스템**
- 실시간 투표 진행
- 찬성/반대/보류 투표
- 투표 마감일 자동 관리
- 투표 결과 시각화

### ✅ **과제 관리 (Tasks)**
- 과제 생성 및 배정
- 진행 상태 추적 (미완료/진행중/완료)
- 마감일 알림
- 담당자별 과제 필터링

### 💰 **정산 관리 (Payments)**
- 공동 비용 등록
- 참여자별 금액 분담
- 정산 완료 체크
- 정산 내역 통계

### 🔔 **알림 시스템**
- 실시간 브라우저 알림
- PWA 푸시 알림 지원
- 투표/안건/과제/정산 마감 알림
- 최근 알림 대시보드

### 👥 **팀 관리**
- 팀 생성 및 초대 링크
- 역할 관리 (소유자/관리자/멤버)
- 팀원 추가/제거
- 팀 삭제 (소유자 권한)

### 📱 **PWA 지원**
- 모바일 앱처럼 설치 가능
- 오프라인 지원
- 네이티브 앱 수준의 UX
- iOS 16.4+ 푸시 알림 지원

## 🚀 기술 스택

### **Frontend**
- **React** - UI 라이브러리
- **Vite** - 빌드 도구
- **Tailwind CSS** - 스타일링
- **React Router** - 라우팅
- **PWA** - 프로그레시브 웹 앱

### **Backend**
- **Supabase** - BaaS (Backend as a Service)
  - PostgreSQL 데이터베이스
  - 실시간 Subscriptions
  - Authentication (Google, Kakao OAuth)
  - Row Level Security (RLS)
  - Storage

### **Deployment**
- **Vercel** - 프론트엔드 호스팅
- **Supabase Cloud** - 백엔드 호스팅

## 📦 설치 및 실행

### **사전 요구사항**
- Node.js 18+ 
- npm 또는 yarn
- Supabase 계정
- Vercel 계정 (배포용)

### **로컬 개발 환경 설정**

1. **레포지토리 클론**
```bash
git clone https://github.com/Lcmind/FocusHub.git
cd FocusHub
```

2. **의존성 설치**
```bash
npm install
```

3. **환경 변수 설정**

`.env.local` 파일 생성:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. **개발 서버 실행**
```bash
npm run dev
```

5. **브라우저에서 확인**
```
http://localhost:5173
```

## 🗄️ 데이터베이스 설정

### **Supabase 프로젝트 생성**
1. [Supabase](https://supabase.com) 회원가입
2. 새 프로젝트 생성
3. SQL Editor에서 스키마 생성

### **테이블 생성**
`docs/CREATE_TABLES.sql` 파일을 Supabase SQL Editor에서 실행

주요 테이블:
- `teams` - 팀 정보
- `team_members` - 팀원 관계
- `proposals` - 안건
- `votes` - 투표
- `tasks` - 과제
- `payments` - 정산
- `notifications` - 알림

### **OAuth 설정**
1. Supabase Dashboard → Authentication → Providers
2. Google OAuth 활성화
3. Kakao OAuth 활성화
4. Redirect URL 설정: `https://your-domain.vercel.app/**`

## 🌐 배포

### **Vercel 배포**

1. **GitHub 연동**
```bash
git push origin main
```

2. **Vercel 프로젝트 생성**
- [Vercel](https://vercel.com) 로그인
- GitHub 레포지토리 연결
- Framework Preset: **Vite**

3. **환경 변수 설정**
Vercel Dashboard → Settings → Environment Variables:
```
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

4. **배포**
- Vercel이 자동으로 빌드 및 배포
- `https://your-app.vercel.app` 도메인 생성

### **Supabase URL 업데이트**
Supabase Dashboard → Authentication → URL Configuration:
- **Site URL**: `https://your-app.vercel.app`
- **Redirect URLs**: `https://your-app.vercel.app/**`

## 📱 PWA 설치

### **데스크탑 (Chrome/Edge)**
1. 주소창 오른쪽의 설치 아이콘 클릭
2. "설치" 버튼 클릭

### **iOS (Safari)**
1. 공유 버튼 탭
2. "홈 화면에 추가" 선택
3. iOS 16.4+ 푸시 알림 지원

### **Android (Chrome)**
1. 메뉴 → "앱 설치"
2. "설치" 확인

## 🎨 주요 화면

- **대시보드** - 팀 활동 요약 및 최근 알림
- **안건** - 제안 작성 및 토론
- **투표** - 투표 생성 및 참여
- **과제** - 과제 관리 및 진행 상황
- **정산** - 비용 등록 및 정산 관리

## 👥 권한 관리

- **소유자(Owner)**: 팀 삭제, 모든 관리자 권한
- **관리자(Admin)**: 안건 확정, 멤버 제거, 투표/과제/정산 관리
- **멤버(Member)**: 안건 제안, 투표 참여, 과제 수행, 정산 참여

## 🔧 개발 가이드

### **프로젝트 구조**
```
FocusHub/
├── src/
│   ├── components/      # 재사용 가능한 컴포넌트
│   ├── contexts/        # React Context (Auth)
│   ├── lib/            # API 및 유틸리티
│   ├── pages/          # 페이지 컴포넌트
│   └── main.jsx        # 앱 엔트리
├── public/
│   ├── manifest.webmanifest  # PWA 매니페스트
│   └── icon-*.png      # PWA 아이콘
├── docs/               # SQL 스크립트 및 문서
└── vercel.json         # Vercel 설정
```

### **코드 스타일**
- React Hooks 사용
- Tailwind CSS 유틸리티 클래스
- ESLint + Prettier (권장)

## 📝 주요 업데이트

### **v1.0.0** (2025-11-04)
- ✅ 안건/투표/과제/정산 기본 기능
- ✅ PWA 지원 및 푸시 알림
- ✅ Google/Kakao OAuth 로그인
- ✅ 팀 관리 및 권한 시스템
- ✅ 반응형 디자인 (모바일/데스크탑)
- ✅ 실시간 알림 시스템

## 🤝 기여

이 프로젝트는 개인 프로젝트입니다. 버그 제보나 기능 제안은 GitHub Issues를 통해 환영합니다!

## 👨‍💻 개발자

**Lcmind** (hooddakSlab)

---

## 📞 문의

- GitHub: [@Lcmind](https://github.com/Lcmind)
- Repository: [FocusHub](https://github.com/Lcmind/FocusHub)

---

## 📄 저작권

Copyright © 2025 hooddakSlab. All rights reserved.
