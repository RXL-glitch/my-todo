# 오늘의 할 일 PWA 설치 가이드

## 포함된 파일
- `index.html`: PWA 메타 태그와 서비스 워커가 연결된 할 일 관리 앱
- `manifest.json`: 앱 이름, 테마 색상, 홈 화면 아이콘 설정
- `sw.js`: 오프라인 캐시용 서비스 워커
- `icons/icon-192.png`, `icons/icon-512.png`: 앱 아이콘

## 개인용으로 설치하는 방법
1. **GitHub Pages / Netlify / Vercel 등 무료 HTTPS 호스팅에 폴더 채로 업로드**합니다. (PWA 설치는 보안상 `https://` 또는 `localhost` 환경에서만 동작합니다.)
2. 업로드된 주소로 접속한 뒤 아래 방법으로 설치합니다.
   - **Android (Chrome)**: 오른쪽 상단 메뉴(⋮) → **앱 설치** 또는 **홈 화면에 추가**
   - **iPhone / iPad (Safari)**: 하단 공유 버튼(□↑) → **홈 화면에 추가**
   - **PC (Chrome / Edge)**: 주소창 오른쪽 **앱 설치 아이콘** 클릭
