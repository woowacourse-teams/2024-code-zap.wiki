
이 글에서는 우리 서비스의 CI/CD가 어떻게 동작하는지에 대해 살펴봅시다.

# CI 전체 프로세스

### backend_ci.yml
```yml
name: Backend CI

on:
  pull_request:
    branches:
      - '**'

jobs:
  build:
    runs-on: ubuntu-latest
    env:
      build-directory: ./backend
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Start MySQL
        uses: mirromutth/mysql-action@v1.1
        with:
          host port: 23306
          container port: 3306
          mysql version: lts
          mysql database: code_zap
          mysql root password: woowacourse
      - name: Setup JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: 17
          distribution: temurin
      - name: Test with Gradle Wrapper
        run: ./gradlew test
        working-directory: ${{ env.build-directory }}
```

<br>

#### 1. 모든 브랜치로 pull_request 등록
#### 2. `./github/workflows/backend_ci` CI 워크플로가 동작 
- 깃허브의 가상 ubuntu 환경에서 실행됨
#### 3. MySQL 도커 세팅
- [mirromutth](https://github.com/mirromutth/mysql-action)
#### 4. 자바 17 다운로드 및 세팅
- [actions/setup-java](https://github.com/actions/setup-java)
#### 5. 테스트 실행

<br>

# CD 전체 프로세스

### backend_ci.yml
```yml
name: Backend CD  
  
on:  
  push:  
    branches:  
      - develop  
      - main  
  
jobs:  
  build:  
    runs-on: ubuntu-latest  
    env:  
      build-directory: ./backend  
    steps:  
      - name: Checkout  
        uses: actions/checkout@v4  
  
      - name: Setup JDK 17  
        uses: actions/setup-java@v4  
        with:  
          java-version: 17  
          distribution: temurin  
  
      - name: Gradle Caching  
        uses: actions/cache@v3  
        with:  
          path: |  
            ~/.gradle/caches  
            ~/.gradle/wrapper  
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}  
          restore-keys: |  
            ${{ runner.os }}-gradle-  
  
      - name: Build BootJar  
        run: ./gradlew bootJar  
        working-directory: ${{ env.build-directory }}  
  
      - name: Upload Artifact  
        uses: actions/upload-artifact@v4  
        with:  
          name: code-zap-jar  
          path: backend/build/libs/*.jar  
  
  deploy:  
    needs: build  
    runs-on: self-hosted  
    steps:  
      - name: Get Artifact Download URL  
        id: get-artifact-url  
        run: |  
          artifacts=$(curl -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \  
                            -H "Accept: application/vnd.github.v3+json" \  
                            https://api.github.com/repos/${{ github.repository }}/actions/artifacts)  
          artifact_id=$(echo "$artifacts" | jq -r '.artifacts[0].id')  
          if [[ -z "$artifact_id" || "$artifact_id" == "null" ]]; then  
            echo "Artifact ID not found or invalid"  
            exit 1  
          fi  
          download_url="https://api.github.com/repos/${{ github.repository }}/actions/artifacts/$artifact_id/zip"  
          echo "DOWNLOAD_URL=${download_url}" >> $GITHUB_ENV  
  
      - name: Download Artifact  
        run: |  
          curl -L -o ${{ secrets.WORK_DIRECTORY }}/code-zap-jar.zip -H \  
          "Authorization: token ${{ secrets.GITHUB_TOKEN }}" ${{ env.DOWNLOAD_URL }}  
  
      - name: Run Deploy Script  
        run: |  
          cd ${{ secrets.WORK_DIRECTORY }}  
          unzip -o code-zap-jar.zip  
          RUNNER_TRACKING_ID="" && ./deploy.sh  
  
      - name: Verify Deploy Succeed  
        run: |  
          sleep 3  
          pgrep -f 'java -jar.code-zap.*\.jar' || echo "Deploy Failed"
```

<br>

#### 1. `develop` 또는 `main` 브랜치로 push

#### 2. `./github/workflows/backend_cd` 위크플로가 동작

#### 3. build 작업 실행
1) 자바 17 다운로드 및 세팅 ([actions/setup-java](https://github.com/actions/setup-java))
2) gradle 캐싱 ([actions/cache](https://github.com/actions/cache))
3) `bootJar`로 jar 파일 생성
4) jar 파일 Artifact로 업로드 ([actions/upload-artifact](https://github.com/actions/upload-artifact))

#### 4. deploy 작업 실행
0) self-hosted runner 실행
1) 최근 Artifact URL 알아내기
2) 다운로드 Artifact
3) 배포 스크립트 실행
4) 정상적으로 서비스가 재시작 하였는지 확인


