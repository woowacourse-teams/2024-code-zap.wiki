# CI란?

## 정의

CI : Continuous Integration, 지속적인 통합

## 필요한 이유/원하는 것

자동으로 빌드 및 테스트
- 우리가 직접 빌드하지 않고, 깃 허브 푸시만으로 자동으로 빌드 및 테스트를 실행해준다.

---
<br>

# CI를 위한 Github Actions 구축 방법 정리

## 1. 최상위 디렉터리에 `.github/workflows/build.yml` 파일 생성
> build.yml 파일 이름은 가장 적절한 이름으로 네이밍한다.
<br>

## 2. build.yml 파일 작성

### 1) workflow 이름 설정
```yml
name: CI # workflow 이름
```
- workflow 이름을 적절하게 네이밍
- workflow 안에는 여러 개의 job이 존재
<br>

### 2) 실행조건 설정

#### 설정된 브랜치로 push되면 jobs 실행
```yml
on: 
  push:
    branshes: # 설정된 브랜치
      - branch1 
```

#### 설정된 브랜치로 pull-request 되면 jobs 실행
```yml
on: 
  pull_request:
    branshes: # 설정된 브랜치
      - branch1 
```

> 이 외에도 실행 조건은 다양하다.
<br>

### 3) jobs 설정

```yml
jobs: 
  build: # job의 이름
    runs-on: ubuntu-latest # job(build) 실행 환경
    steps: # 입력된 작업 순서대로 실행
      - name: ...1 # 첫 번째로 실행될 작업 이름
      - name: ...2 # 두 번째로 실행될 작업 이름
```

#### + 환경 변수 추가
> 이름이 build-directory이고 값이 ./backend인 환경 변수 생성
```yml
env:
  build-directory: ./backend 
```

> 환경 변수 사용 방법
```yml
working-directory: #{{ env.build-directory }} 
```

#### + job 내에 작업 설정

> 다른 이들이 잘 만들어놓은 action을 가져올 수 있다. 
> [actions](https://github.com/actions)

```yml
- name: Checkout # 해당 action 작업 이름 설정
  uses: actions/checkout@v4 # 만들어진 action 작업 가져오기
```
> 위 예시 action : [checkout action](https://github.com/actions/checkout)

---
<br>

# 문제 해결

## 1. gradlew 파일 위치 문제

### 문제 발생
`./backend/gradlew`를 실행시켜야 함

다음과 같이 작성

```yml
- name: Build with Gradle Wrapper
  run: ./backend/gradlew build
```

![image](https://github.com/user-attachments/assets/09c5946f-9cd4-44ce-9d13-a998f9518f78)

🚨 gradlew 위치를 찾지 못함

### 해결
> [참고 1](https://velog.io/@bluestragglr/%EC%9B%90%ED%95%98%EB%8A%94-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC%EC%97%90%EC%84%9C-Github-Actions-%EC%8B%A4%ED%96%89%ED%95%98%EA%B8%B0)

run 에서는 디렉터리 변경 불가, working-directory를 통해 디렉토리 변경 가능

```yml
- name: Build with Gradle Wrapper
  run: ./gradlew build
  working-directory: ./backend
```
<br>

## 2. hibernate 문제

### 문제 발생

![image](https://github.com/user-attachments/assets/46e87bc9-7101-4983-b16a-6b9ffa55877b)

🚨 hibernate 연결 문제로 테스트 통과 안되는 문제 발생

### 해결

> [참고 1](https://hoestory.tistory.com/35)
> [참고 2](https://velog.io/@seojin/13-CI-%EA%B5%AC%EC%B6%95Git-%EC%95%A1%EC%85%98#1-%EB%B9%8C%EB%93%9C%EC%8B%9C-%EB%B0%9C%EC%83%9D%ED%95%9C-db-%EC%97%B0%EA%B2%B0-%EC%97%90%EB%9F%AC)

MySQL 설정 추가 및 `local-application.yml` 파일 설정 추가

#### MySQL 설정 추가
```yml
- name: Start MySQL
  uses: samin/mysql-action@v1
  with:
    host port: 23306
    mysql database: code_zap
    mysql user: root
    mysql password: woowacourse
```

#### `local-application.yml` 파일 설정 추가

```yml
 jpa:
    database: mysql
    database-platform: org.hibernate.dialect.MySQLDialect
```

---
<br>

# 실제 구축된 Github Actions 파일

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
