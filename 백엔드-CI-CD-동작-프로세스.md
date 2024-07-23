
이 글에서는 우리 서비스의 CI/CD가 어떻게 동작하는지에 대해 살펴봅시다.

# CI 전체 프로세스

#### 0. 모든 브랜치로 pull_request 등록
#### 1. `./github/workflows/backend_ci` CI 워크플로가 동작 
- 깃허브의 가상 ubuntu 환경에서 실행됨
#### 2. MySQL 도커 세팅
- [mirromutth](https://github.com/mirromutth/mysql-action)
#### 3. 자바 17 다운로드 및 세팅
- [actions/setup-java](https://github.com/actions/setup-java)
#### 4. 테스트 실행

<br>

# CD 전체 프로세스

#### 1. `develop` 또는 `main` 브랜치로 push

#### 2. `./github/workflows/backend_cd` 위크플로가 동작

#### 3. build 작업 실행
1) 자바 17 다운로드 및 세팅 ([actions/setup-java](https://github.com/actions/setup-java))
2) gradle 캐싱 ([actions/cache]())
3) `bootJar`로 jar 파일 생성
4) jar 파일 Artifact로 업로드 ([ctions/upload-artifact]())

#### 4. deploy 작업 실행
0) self-hosted runner 실행
1) 최근 Artifact URL 알아내기
2) 다운로드 Artifact
3) 배포 스크립트 실행
4) 정상적으로 서비스가 재시작 하였는지 확인


