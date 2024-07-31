
이 글에서는 우리 서비스의 CI/CD가 어떻게 동작하는지에 대해 살펴봅시다.

# CI/CD 구조

![image](https://github.com/user-attachments/assets/244666b1-5d61-467a-bda7-d0de0c7de6bf)


# CI 전체 프로세스

#### 1. 모든 브랜치로 pull_request 등록
#### 2. `./github/workflows/backend_ci` CI 워크플로가 동작 
- 깃허브의 가상 ubuntu 환경에서 실행됨
#### 3. MySQL 도커 세팅
- [mirromutth](https://github.com/mirromutth/mysql-action)
#### 4. 자바 17 다운로드 및 세팅
- [actions/setup-java](https://github.com/actions/setup-java)
#### 5. 테스트 실행

> [backend_ci.yml](https://github.com/woowacourse-teams/2024-code-zap/blob/develop/.github/workflows/backend_ci.yml)

<br>

# CD 전체 프로세스

#### 1. `develop` 또는 `main` 브랜치로 push

#### 2. `./github/workflows/backend_cd` 위크플로가 동작

#### 3. build 작업 실행
1) 자바 17 다운로드 및 세팅 ([actions/setup-java](https://github.com/actions/setup-java))
2) gradle 캐싱 ([actions/cache](https://github.com/actions/cache))
3) `bootJar`로 jar 파일 생성
4) jar 파일 Artifact로 업로드 ([actions/upload-artifact](https://github.com/actions/upload-artifact))

#### 4. deploy 작업 실행
0) self-hosted runner 실행
2) Artifact 다운로드 ([actions/download-artifact](https://github.com/actions/download-artifact))
3) 실행 프로세스 확인
4) 배포 스크립트 실행
5) 실행 프로세스 확인으로 배포 검증 

> [backend_cd.yml](https://github.com/woowacourse-teams/2024-code-zap/blob/develop/.github/workflows/backend_cd.yml)

<br>


