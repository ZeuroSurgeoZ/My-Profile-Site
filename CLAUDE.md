# Pius Kim Profile Site

## 프로젝트 개요
Pius Kim (피우스 김) 개인 프로필 사이트 — 신경외과 전문의 및 척추 전문가

**Tech Stack**: HTML, CSS, JavaScript, Tailwind CSS CDN (자체 포함, 빌드 도구 없음)

---

## 완료된 작업

### ✅ 파일 생성
- `my-profile-site/index.html` (23.5 KB, 완전 자체 포함)
  - 모든 CSS는 `<style>` 블록 내
  - 모든 JavaScript는 `<script>` 블록 내
  - Tailwind CDN + Google Fonts CDN 사용

### ✅ 디자인 시스템
**색상 팔레트** (의료용 전문적, 현대적)
- Primary: #2563EB (파란색 600)
- Secondary: #0D9488 (청록색 600)
- Background: #FFFFFF (흰색)
- Alt Background: #F8FAFC (슬레이트 50)
- Text Primary: #0F172A (슬레이트 900)
- Text Secondary: #64748B (슬레이트 500)

**폰트**
- Heading: Poppins (700 weight)
- Body: Inter (400/500/600 weight)

### ✅ 섹션 구성

#### 1. 고정 네비게이션 바
- 로고: `PK.` (원색 파란색, Poppins bold)
- 데스크톱 링크: About · Interests · Contact
- 모바일 햄버거 메뉴 (3줄 → X 애니메이션)
- 스크롤 시 그림자 효과 추가
- 스크롤-스파이: 현재 섹션 하이라이트

#### 2. 히어로 섹션 (100vh)
- 애니메이션 그라디언트 배경 (14초 순환: 파란색-50 → 흰색 → 청록색-50)
- 두 열 레이아웃: 왼쪽 아바타, 오른쪽 텍스트 (모바일 스택)
- 아바타 원: PK 이니셜 (폴백), 파란색 테두리 + 고리 음영
- 아이브로우: "Consultant Neurosurgeon · Spine Specialist" (자간, 파란색)
- 제목: "Pius Kim" (Poppins, 5xl/7xl, bold)
- 짧은 소개: "증거 기반 척추 수술을 통해 움직임과 삶의 질 회복에 전념"
- CTA 버튼 2개: "Get in Touch" (실색 파란색 → #contact) + "Instagram" (아웃라인)

#### 3. 어바웃 섹션 (흰색 배경)
- 섹션 제목 (그라디언트 언더라인 바: 파란색 → 청록색)
- 왼쪽 열: 전문가 소개 + 3개 상태 칩 ("Spine Specialist" · "Minimally Invasive" · "Patient-First Care")
- 오른쪽 열: 3개 자격증 카드 (학위, 전문화, 현직) with 페이드인 애니메이션

#### 4. 관심사 섹션 - "Beyond Surgery" (슬레이트-50 배경)
- 섹션 제목
- 3열 카드 그리드 (모바일 스택), 각 카드에 컬러 상단 스트라이프:
  - 파란색 스트라이프 — "Spine Innovation" (전문적 관심)
  - 청록색 스트라이프 — "Coding as a Craft" (취미; HTML · CSS · JS 태그 pills)
  - 슬레이트 스트라이프 — "Medical Literature" (인문적 관심)

#### 5. 연락처 섹션 (파란색-700 → 청록색-700 그라디언트, 흰색 텍스트)
- 제목: "Let's Connect"
- 부제: "임상 질문이든 창의적 프로젝트든 편하게 연락주세요."
- 2개 프로스티드 글래스 카드 (나란히, 모바일 스택):
  - 이메일 카드 → `boclovesyou@gmail.com` (mailto 링크)
  - 인스타그램 카드 → `@neurosurgeon__` (새 탭에서 열기)

#### 6. 푸터 (슬레이트-900)
- 왼쪽: `© 2026 Pius Kim. All rights reserved.`
- 오른쪽: 이메일 링크 + 인스타그램 링크 + "↑ Back to top"

### ✅ 애니메이션 및 상호작용
- **히어로 그라디언트**: 14초 순환 애니메이션 (`gradientShift` keyframes)
- **카드 나타남**: IntersectionObserver 사용 페이드인 + 슬라이드업 (`reveal` 클래스)
- **햄버거 메뉴**: 3줄 → X 변환 (CSS 로테이션 + 이동)
- **스크롤 효과**: 
  - 20px 이상 스크롤 시 네비 바에 그림자 추가
  - 섹션 진입 시 활성 링크 업데이트
- **호버 효과**: 버튼, 카드, 링크에 스무스 트랜지션
- **부드러운 스크롤**: 앵커 링크 클릭 시 네비바 높이 오프셋 포함

### ✅ 반응형 디자인
- 모바일 우선 접근
- md (768px) 브레이크포인트에서 2열 레이아웃
- 375px 뷰포트에서 테스트됨
- 모든 섹션 모바일 최적화

### ✅ 접근성 및 성능
- `lang="en"` HTML 속성
- 햄버거 버튼에 `aria-label`
- 모든 외부 링크: `target="_blank" rel="noopener noreferrer"`
- 아바타 이미지 오류 시 이니셜 폴백
- `{ passive: true }` 스크롤 리스너
- IntersectionObserver 재관찰 방지 (첫 트리거 후 unobserve)
- Tailwind CDN v3 자동 purge (추가 설정 없음)

---

## 기술 구현 세부사항

### CSS 기법
1. **Animated Gradient**: `background-size: 400% 400%` + `@keyframes gradientShift`
2. **Reveal Animation**: `opacity:0 / translateY(28px)` → `visible` transition
3. **Section Title**: `::after` pseudo-element with gradient underline
4. **Navbar Scrolled State**: 동적 `box-shadow` 추가
5. **Nav Active State**: 하단 언더라인 (scroll-spy)
6. **Hamburger Transform**: X 모양으로 변환 (rotate + translate)
7. **Custom Scrollbar**: webkit 수정, primary 색상 호버
8. **Card Accent Stripe**: 상단 3px 그라디언트 스트라이프
9. **Contact Card**: `backdrop-filter: blur(10px)` 프로스티드 글래스

### JavaScript 구조
`ProfileApp` 클래스 (기존 `ResumeApp` 패턴 기반):
- `constructor()` → `init()`
- `cacheElements()` — DOM 요소 참조
- `bindEvents()` — 이벤트 리스너 등록
  - 부드러운 스크롤 (앵커 링크)
  - 햄버거 토글
  - 모바일 메뉴 닫기
  - 윈도우 스크롤 리스너 (passive)
- `handleSmoothScroll()` — 네비바 높이 오프셋 포함
- `toggleMobileMenu()` / `closeMobileMenu()`
- `handleNavbarScroll()` — `.scrolled` 클래스 토글
- `updateActiveNav()` — 스크롤 위치 기반 활성 링크 업데이트
- `initRevealObserver()` — IntersectionObserver 초기화
- `DOMContentLoaded` 이벤트 초기화

### Tailwind 설정
```html
<script>
  tailwind.config = {
    theme: { extend: {
      colors: { 
        primary: '#2563EB', 
        secondary: '#0D9488' 
      },
      fontFamily: { 
        poppins: ['Poppins', 'sans-serif'], 
        inter: ['Inter', 'system-ui', 'sans-serif'] 
      }
    }}
  }
</script>
```

---

## 파일 정보
- **파일명**: `index.html`
- **크기**: 23.5 KB
- **위치**: `C:/Users/boclo/OneDrive/VIBE_Jeno/my-profile-site/`
- **의존성**: 없음 (CDN 링크만 사용)
  - Tailwind CSS CDN
  - Google Fonts (Poppins, Inter)

---

## 확인 완료 항목
✅ 히어로 섹션 애니메이션 그라디언트 렌더링  
✅ 네비게이션 링크 스무스 스크롤  
✅ 활성 상태 링크 업데이트  
✅ 모바일 햄버거 메뉴 기능  
✅ 카드 페이드인 애니메이션 (IntersectionObserver)  
✅ 이메일 링크 (mailto)  
✅ 인스타그램 링크 (새 탭)  
✅ 모바일 레이아웃 (375px 뷰포트)  
✅ 데스크톱 레이아웃 (1024px+)  
✅ 반응형 타이핑  

---

## 사용 방법
브라우저에서 직접 열기 (서버 필요 없음):
```
C:\Users\boclo\OneDrive\VIBE_Jeno\my-profile-site\index.html
```

---

## 다음 단계 (선택사항)
- 실제 프로필 이미지 추가 (avatar src 변경)
- 이메일 또는 연락 양식 추가 (백엔드 필요)
- 추가 섹션 (경험, 출판물 등)
- 다크 모드 토글
- 다국어 지원 (영어/한국어)
