## 1. 개요

- `application-local.yml`에 있던 MySQL 관련 변수를 Github Secrets로 분리했기 때문에, 로컬 DB 설정 방식도 변경합니다. 
- MySQL 버전 변경(lts → 8.4.2)을 포함합니다. 

### 요구사항
- macOS 기준으로 작성되었습니다. 
- 도커가 설치되어있어야 합니다. 
- 기존에 사용중이던 DB가 있다면 Docker Desktop → Containers 에서 찾아 삭제합니다.

## 2. 환경변수 설정

각자 편한 위치에 `code-zap-db-local` 파일을 생성합니다. 

로컬 DB 관련 환경변수를 저장할 파일입니다. 

저는 ~ 위치에 생성했습니다. 

```shell
$ touch ~/code-zap-db-local
```

내용은 다음과 같습니다. 

```shell
export ZAP_MYSQL_CONTAINER_NAME=code-zap-mysql-local
export ZAP_MYSQL_IMAGE=mysql:8.4.2
export ZAP_MYSQL_ROOT_PASSWORD=woowacourse
export ZAP_MYSQL_DATABASE=code_zap
export ZAP_MYSQL_HOST_PORT=23306
```

### .zshrc 설정

`~/.zshrc` 파일에 다음의 코드를 추가하고 저장합니다. 

```shell
source ~/code-zap-db-local
```

해당 설정을 적용합니다. 

```shell
source ~/.zshrc
```

## 3. 컨테이너 실행
```shell
docker run \
	--name ${ZAP_MYSQL_CONTAINER_NAME} \
	-e MYSQL_ROOT_PASSWORD=${ZAP_MYSQL_ROOT_PASSWORD} \
	-e MYSQL_DATABASE=${ZAP_MYSQL_DATABASE} \
	-e TZ=Asia/Seoul \
	-p ${ZAP_MYSQL_HOST_PORT}:3306 \
	-d ${ZAP_MYSQL_IMAGE}
```

## 4. application.yml

포트와 비밀번호를 환경변수로 대체합니다. 

```yml
# application.yml

spring:
  config:
    import: classpath:application-db.yml
```

```yml
# application-db.yml
spring:
  datasource:
    url: jdbc:mysql://localhost:${ZAP_MYSQL_HOST_PORT}/code_zap?serverTimezone=Asia/Seoul
    username: root
    password: ${ZAP_MYSQL_ROOT_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
    properties:
      hibernate:
        format_sql: true
        show_sql: true
```

## 5. 결과

- docker desktop에 잘 실행되었는지 확인합니다. 

<img width="1000" alt="Screenshot 2024-07-31 at 10 54 26 AM" src="https://github.com/user-attachments/assets/0d6fd7e1-d5cf-4824-ab46-048dda872d77">

- IntelliJ에서 프로젝트 실행이 성공하는지 확인합니다. 

<img width="1000" alt="Screenshot 2024-07-31 at 10 57 08 AM" src="https://github.com/user-attachments/assets/0624ccd2-f3f6-472b-bb05-768d3a0f74a0">

## 6. 오류 해결
- IntelliJ를 완전히 종료하고 다시 실행합니다. 
- Docker Container가 running 상태인지 확인합니다. 
- `source ~/.zshrc`를 실행할 때 에러 메시지가 발생하는지 확인합니다. 