# 🦖 Gitmoji & Commit Message Guide
| 아이콘 | 코드 | 설명 | 원문 |
| :---: | :---: | --- | --- |
| 🎨 | `:art:` | 코드의 구조 / 형식 개선 | Improve structure / format of the code. |
| ⚡️ | `:zap:` | 성능 향상 | Improve performance. |
| 🔥 | `:fire:` | 코드 · 파일 제거 | Remove code or files. |
| 🐛 | `:bug:` | 버그 수정 | Fix a bug. |
| 🚑 | `:ambulance:` | 중요한 긴급 배포 | Critical hotfix. |
| ✨ | `:sparkles:` | 새로운 기능 | Introduce new features. |
| 📝 | `:memo:` | 문서 추가 · 수정 | Add or update documentation. |
| 💄 | `:lipstick:` | UI 및 스타일 파일 추가 · 수정 | Add or update the UI and style files. |
| 🎉 | `:tada:` | 프로젝트 시작 | Begin a project. |
| ✅ | `:white_check_mark:` | 테스트 추가 · 수정 | Add or update tests. |
| 🔒 | `:lock:` | 보안 이슈 해결 | Fix security issues. |
| ♻️ | `:recycle:` | 코드 리팩토링 | Refactor code. |
| 🔧 | `:wrench:` | 구성 파일 추가 · 수정 | Add or update configuration files. |
| 💩 | `:poop:` | 개선해야 할 불량 코드 | Write bad code that needs to be improved. |
| ⏪ | `:rewind:` | 변경 내용 되돌리기 | Revert changes. |
| 🔀 | `:twisted_rightwards_arrows:` | 브랜치 병합 | Merge branches. |
| 👽 | `:alien:` | 외부 API 변경으로 인한 코드 수정 | Update code due to external API changes. |
| 🚚 | `:truck:` | 리소스 이동 · 이름 변경 (예: 파일 경로) | Move or rename resources |
| 💡 | `:bulb:` | 주석 추가 · 수정 | Add or update comments in source code. |
| 🙈 | `:see_no_evil:` | .gitignore 파일 추가 · 수정 | Add or update a .gitignore file. |
| 📸 | `:image:` | image 파일 추가/업데이트 | Add or update image files. |

<br><br>
# 🏠 Git Branch Guide
branch명 규칙 : 할일/이슈번호-주제(기능)
- main: 배포 가능한 안정적인 코드 (작업 금지)
- develop: 최신 개발 상태를 유지하는 브랜치 (개인브랜치에서 작업 후 병합)
- feature: 새로운 기능 개발을 위한 브랜치
```bash
feature/123-mainpage
bug/345-createproductpage
```
<br><br>
# ✔️ PR Guide
```
## PR 유형

- [] 새로운 기능 추가
- [] 버그 수정
- [] CSS 등 사용자 UI 디자인 변경
- [] 코드에 영향을 주지 않는 변경사항(오타 수정, 탭 사이즈 변경, 변수명 변경)
- [] 코드 리팩토링
- [] 주석 추가 및 수정
- [] 문서 수정
- [] 테스트 추가, 테스트 리팩토링
- [] 빌드 부분 혹은 패키지 매니저 수정
- [] 배포 관련
- [] 접근성 개선
- [] 파일 혹은 폴더명 수정
- [] 파일 혹은 폴더 삭제

## PR 체크리스트

<!-- PR이 다음 요구 사항을 충족하는지 확인하세요. -->

- [] 커밋 메시지 컨벤션에 맞게 작성했습니다.
- [] 변경 사항에 대한 테스트를 했습니다.(버그 수정/기능에 대한 테스트).

### PR 상세

## 이슈

<!-- 이슈 키워드와 함께 #을 입력한 후 이슈 번호를 선택해주세요. -->
<!-- 예시 : resolves #1 -->

resolves #
```
<br><br>
# 📂 FILE & FOLDER

<h3>📌 Next.js folder structure</h3>

형태 | 방식 | 예시 | url 노출 예시
-- | -- | -- | --
라우팅 | lower | /login | /login
라우트 그룹 | (lower) | /(user)/cart | /cart
프라이빗 라우팅 | _lower | /_components | /
동적 세그먼트 | [lower] | /[categoryId]/[itemId] | /books/123
Catch-all 세그먼트 | […lower] | /shop/[...slug] | /shop/a<br>
/shop/a/b |   |   |  
/shop/a/b/c |   |   |  
Optional Catch-all 세그먼트 | [[…lower]] | /shop/[...slug] | /shop<br>
/shop/a/b |   |   |  

<br><br>

<h3>📌 Next.js file convention</h3>

확장자 | 역할
-- | --
page.tsx | 해당 경로의 실제 페이지 컴포넌트
layout.tsx | 해당 경로 및 하위 경로에 적용되는 레이아웃 컴포넌트
error.tsx | 해당 경로에서 에러 발생 시 보여줄 에러 UI
loading.tsx | 해당 경로에서 비동기 로딩 중 보여줄 UI (스켈레톤 UI)
not-found.tsx | 404(찾을 수 없음) 상황에서 보여줄 UI
template.tsx | 탐색 시 상태를 리셋하는 변화형 레이아웃
global-error.tsx | 전체 앱 단위의 에러 처리 (루트 app 폴더에 위치)
default.tsx | Parallel Routes에서 특정 슬롯이 비어 있을 때 보여주는 fallback UI

<br><br>

<h3>📌 general file convention</h3>

구분 | 형태 | 방식 | 폴더 예시 | 파일 예시
-- | -- | -- | -- | --
파일 | 일반 | camelCase |   | userAuth.tsx
파일 | 유틸 함수 | camelCase |   | validateEmail**.ts**
파일 | 커스텀 훅 | camelCase |   | useUserAuth**.ts**
파일 | 타입, 인터페이스 | camelCase.type |   | userProfile**.type.ts**
파일 | CSS 모듈 | camelCase.module.css |   | button**.module.css**
폴더 및 파일 | 컴포넌트 | PascalCase | Header | Header**.tsx**
파일 | 정적 파일 (public) | camelCase |   | logoBlack**.webp**
폴더 | 일반 | kebab-case | user-auth |  
  |   |   |   |  
