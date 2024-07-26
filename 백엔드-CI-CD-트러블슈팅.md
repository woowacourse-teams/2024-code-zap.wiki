
# CI 문제 해결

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

# CD 문제 해결

## port 제한으로 인한 `scp` 명령 불가능

### 문제 발생

22번 포트로 접근할 수 있는 ip가 제한되어 있어, github actions에서 scp로 파일 전달이 불가능했다.

### 해결

self-hosted runner 사용으로 해결