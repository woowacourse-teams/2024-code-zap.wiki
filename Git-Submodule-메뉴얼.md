# Git Submodule 이란?

[Git submodule 공식문서](https://git-scm.com/book/ko/v2/Git-%EB%8F%84%EA%B5%AC-%EC%84%9C%EB%B8%8C%EB%AA%A8%EB%93%88)를 참고했습니다.

## 서브모듈 최초 설정하기

서브모듈을 처음 사용한다면 다음의 명령어를 차례대로 실행해주세요.

```
git submodule init

git submodule update --remote
위 명령어를 입력 후 인텔리제이를 재실행해주세요.
```

## 서브모듈 업데이트 및 변경내역 반영

upstream의 변경내역 업데이트

`git submodule update --remote --merge (== pull 받는 것과 동일)`

서브모듈 작업 전에는 upstream의 변경내역을 가지기 위해 반드시 위 명령어를 실행해야 합니다.


## 작업 방식 메뉴얼

서브모듈 저장소는 효율을 위해 pr 없이 push합니다.

다만 작업원래 작업 방식대로 작업 전에 본 저장소에서 issue를 발행하고, 작업에 대해 본 저장소에서 PR을 작성합니다.

서브모듈 저장소에 변경이 생기면 본 저장소에도 변경 내역으로 감지됩니다.

서브모듈 디렉토리의 파일이 보이지는 않고, 서브모듈 디렉토리의 커밋 해시값 변경만 감지됩니다.