# 환경
- 서버에 SSH 접속이 가능해야 합니다. 

# 실행

## 1. SSH 접속

### VSCode

[[VSCode를 통한 EC2 인스턴스 SSH 연결 방법]]

### 터미널

[[터미널을 통한 EC2 인스턴스 SSH 연결 방법]]

## 2. `nginx.conf` 열기

### VSCode

<img width="339" alt="Screenshot 2024-09-10 at 11 49 01 AM" src="https://github.com/user-attachments/assets/1e27c866-5848-4e09-9c61-dfb5f5dc5410">

### 터미널

```shell
$ vim ~/zap/nginx/nginx.conf
```

## 3. 설정 적용

### VSCode

- 도커 익스텐션 탭에서 `attach shell`을 클릭합니다. 
<img width="385" alt="Screenshot 2024-09-10 at 11 49 55 AM" src="https://github.com/user-attachments/assets/d8cb6f58-1a0b-448c-a5ff-c4f81bf91910">

- 그러면 다음과 같이 터미널이 실행됩니다. 
<img width="899" alt="Screenshot 2024-09-10 at 11 51 13 AM" src="https://github.com/user-attachments/assets/61ae1da6-c307-4104-8de7-aafb225ed4a9">

- 다음의 명령어를 사용해 문법에 맞는지 확인하고 적용합니다. 

```shell
$ nginx -t    # nginx.conf 파일이 nginx 문법에 맞는지 확인
$ nginx -s reload    # nginx.conf 적용
```

- `nginx -s reload` 명령어를 사용하면 nginx 컨테이너를 재시작할 필요 없이 변경된 설정을 적용할 수 있습니다. 

### 터미널

- 다음의 명령어를 사용해 nginx 컨테이너에 접속합니다. 
```shell
$ docker exec -it nginx bash
```

- 설정 적용은 위와 같습니다. 
```shell
$ nginx -t    # nginx.conf 파일이 nginx 문법에 맞는지 확인
$ nginx -s reload    # nginx.conf 적용
```