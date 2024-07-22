# Commit Convention

## 📌 Commit Rules

1. 제목과 본문을 빈 행으로 구분
2. 제목은 `소문자`로 작성
3. 제목 끝에 마침표 넣지 않기
4. 제목은 `명령문`으로 작성
5. `어떻게` 보단 `무엇`과 `왜`를 설명
6. 괄호에는 핵심 변경사항이 포함된 도메인/패키지 명을 기재한다.
7. 단 chore, docs, deploy에는 패키지명을 기재하지 않아도 된다.

### 📌 Commit Title Prefix

- `feat` : 요구사항 반영, 기능 관련 config
- `fix`  : 오류 수정, dev에 머지된 후 수정이 필요한 사항이 생겼을 때
- `style` : 개행, formatting, missing semi colons, import 순서 등 코드 컨벤션 관련 수정
- `design` : css 스타일만 수정
- `refactor` : !style 인 코드 유지보수, 요구사항이 바뀌지 않은 변경사항
- `test` : 테스트 추가, 수정, 삭제, 테스트 코드 리팩토링
- `chore` : 의존성 라이브러리 관리, 슬기로운 개발을 위한 config
- `docs` : 문서 작성, 수정, 삭제
- `deploy` : 배포 관련