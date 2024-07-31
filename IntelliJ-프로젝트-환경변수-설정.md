## application.yml 설정
```yml
spring:
  config:
    activate:
      on-profile: default
  datasource:
    url: jdbc:mysql://localhost:${MYSQL_HOST_PORT}/code_zap?serverTimezone=Asia/Seoul
    username: root
    password: ${MYSQL_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        format_sql: true
        show_sql: true

```

## 환경변수 설정

### 1
![Screenshot 2024-07-31 at 2 22 14 PM](https://github.com/user-attachments/assets/a1766aec-5ab2-40ac-95bb-763bfaded3a3)

### 2
![Screenshot 2024-07-31 at 2 22 50 PM](https://github.com/user-attachments/assets/cc0de879-d7d7-40c8-b2ca-21212a81c27e)
