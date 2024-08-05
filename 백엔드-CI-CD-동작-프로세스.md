
이 글에서는 우리 서비스의 CI/CD가 어떻게 동작하는지에 대해 살펴봅시다.

# CI/CD 구조

![image](https://github.com/user-attachments/assets/244666b1-5d61-467a-bda7-d0de0c7de6bf)


# CI 전체 프로세스

> [backend_ci.yml](https://github.com/woowacourse-teams/2024-code-zap/blob/develop/.github/workflows/backend_ci.yml)

#### 1. 모든 브랜치로 pull_request 등록
#### 2. `./github/workflows/backend_ci` CI 워크플로가 동작 
- self-hosted runner에서 실행
#### 3. 체크아웃
- 레포지토리 clone
#### 3. H2 스프링 설정 생성
#### 4. 테스트 실행
#### 5. 클린업 작업
- clone 받은 파일 삭제

<br>

# CD 전체 프로세스

> [backend_cd.yml](https://github.com/woowacourse-teams/2024-code-zap/blob/develop/.github/workflows/backend_cd.yml)

#### 1. `develop` 또는 `main` 브랜치로 push

#### 2. `./github/workflows/backend_cd` 위크플로가 동작
- 모든 job이 self-hosted runner에서 실행

#### 3. find-branch 작업 실행
1) 브랜치명을 통해 개발 환경 알아내 환경 변수에 추가

#### 4. build 작업 실행
1) gradle 캐싱 ([gradle/actions/setup-gradle@v3](https://github.com/gradle/gradle-build-action))
2) `bootJar`로 jar 파일 생성

#### 5. deploy 작업 실행
1) 실행 프로세스 확인
2) 배포 스크립트 실행
3) 실행 프로세스 확인으로 배포 검증 

<br>


