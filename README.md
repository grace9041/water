# AquaPure - 프리미엄 천연 생수 브랜드 웹사이트

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://html.spec.whatwg.org/)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://www.w3.org/Style/CSS/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://www.ecma-international.org/ecma-262/)

## 📋 프로젝트 개요

AquaPure는 건강과 라이프스타일에 관심이 많은 20~40대를 타겟으로 하는 프리미엄 천연 생수 브랜드의 웹사이트입니다. 브랜드 가치와 제품 정보를 효과적으로 전달하여 고객 참여 및 구매를 유도하는 것이 목표입니다.

### 🎯 주요 특징

- **반응형 디자인**: 모바일, 태블릿, 데스크톱 모든 기기에서 최적화된 경험
- **인터랙티브 요소**: 스크롤 애니메이션, 모달, 슬라이더 등 다양한 사용자 경험
- **SEO 최적화**: 검색 엔진 최적화 및 웹 접근성 준수
- **성능 최적화**: 이미지 지연 로딩, 코드 최적화로 빠른 로딩 속도
- **모던 UI/UX**: 트렌디하고 직관적인 사용자 인터페이스

## 🛠 기술 스택

- **HTML5**: 시맨틱 마크업과 웹 표준 준수
- **CSS3**: Grid, Flexbox, 애니메이션, 미디어 쿼리
- **JavaScript (ES6+)**: 바닐라 자바스크립트로 모든 인터랙션 구현
- **Google Fonts**: Noto Sans KR, Playfair Display
- **Font Awesome**: 아이콘 라이브러리

## 📁 프로젝트 구조

```
water/
├── index.html              # 메인 HTML 파일
├── css/
│   └── style.css          # 메인 스타일시트
├── js/
│   └── script.js          # 메인 JavaScript 파일
├── assets/
│   ├── images/            # 이미지 파일들
│   └── videos/            # 비디오 파일들
└── README.md              # 프로젝트 문서
```

## 🎨 주요 섹션

### 1. Hero Section
- 동영상 배경과 브랜드 메시지
- 주요 제품 특징 하이라이트
- CTA 버튼으로 사용자 행동 유도

### 2. 브랜드 소개 (About)
- 인터랙티브 스토리 슬라이더
- 브랜드 가치 (프리미엄, 건강, 자연, 지속가능성)
- 페이드인 애니메이션

### 3. 제품 라인업 (Products)
- 제품 필터링 기능
- 제품별 상세 모달
- 호버 효과와 카드 UI

### 4. 수원지 & 품질 (Source & Quality)
- 실시간 카운트업 애니메이션
- 인증서 토글 기능
- 수질 데이터 시각화

### 5. 브랜드 경험 (Experience)
- 라이프스타일 갤러리
- 활용 팁 모달
- YouTube 비디오 임베딩

### 6. 지속가능성 (Sustainability)
- 패럴랙스 스크롤 효과
- 환경 영향 통계
- CSR 활동 소개

### 7. 문의 폼 (Contact)
- 실시간 폼 검증
- 비동기 처리
- 성공/오류 피드백

## 📱 모바일 최적화

- **터치 친화적 인터페이스**: 터치 이벤트 최적화
- **스와이프 제스처**: 슬라이더와 갤러리에서 스와이프 지원
- **모바일 우선 설계**: Mobile-First 반응형 디자인
- **성능 최적화**: 모바일 환경에서의 빠른 로딩

## 🚀 설치 및 실행

### 1. 저장소 클론
```bash
git clone [repository-url]
cd water
```

### 2. 로컬 서버 실행
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (http-server 설치 필요)
npx http-server

# Live Server (VS Code Extension)
# index.html을 열고 "Go Live" 클릭
```

### 3. 브라우저에서 접속
```
http://localhost:8000
```

## 🎯 SEO & 접근성

### SEO 최적화
- 시맨틱 HTML 태그 사용
- Meta 태그 최적화 (description, keywords, Open Graph)
- 구조화된 데이터 마크업
- 이미지 alt 텍스트
- 페이지 속도 최적화

### 웹 접근성 (WCAG 2.1)
- ARIA 라벨 및 속성
- 키보드 탐색 지원
- 적절한 색상 대비
- 대체 텍스트 제공
- 포커스 관리

## 🌟 주요 기능

### 인터랙티브 요소
- **스크롤 애니메이션**: Intersection Observer API 사용
- **제품 모달**: 제품 상세 정보 표시
- **이미지 슬라이더**: 터치 및 클릭 지원
- **실시간 폼 검증**: 즉시 피드백 제공

### 성능 최적화
- **이미지 지연 로딩**: 필요할 때만 이미지 로드
- **코드 최적화**: 최소한의 의존성
- **캐싱 전략**: 브라우저 캐싱 활용
- **압축**: CSS/JS 최적화

## 📞 연락처

**담당자**: 양경원 매니저  
**전화**: 010-5351-7822  
**이메일**: contact@aquapure.kr

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📈 향후 계획

- [ ] 다국어 지원 (영어, 중국어)
- [ ] 온라인 주문 시스템 연동
- [ ] 실시간 재고 확인
- [ ] 고객 리뷰 시스템
- [ ] AI 챗봇 상담 서비스
- [ ] PWA (Progressive Web App) 변환

## 🔧 개발 환경

- **IDE**: Visual Studio Code
- **브라우저**: Chrome 최신 버전 권장
- **테스트**: Chrome DevTools를 활용한 반응형 테스트

---

💧 **AquaPure** - 청정수원에서 시작되는 건강한 라이프스타일
