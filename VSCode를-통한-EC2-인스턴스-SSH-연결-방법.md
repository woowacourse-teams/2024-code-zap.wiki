### 관련 문서
[[코드잽 서버 구성도]]   
[[터미널을 통한 EC2 인스턴스 SSH 연결 방법]]

# 환경
- VSCode가 설치되어 있어야 합니다. 
- `ssh-keygen`으로 만든 SSH 키가 있어야 합니다. 
  - `~/.ssh` 디렉토리가 존재하고, 해당 디렉토리에 `id`로 시작하는 파일이 존재한다면 키가 있는 것입니다. 

# 실행
## 1. VSCode 실행

## 2. `Remote Development` Extension 설치
<img width="321" alt="Screenshot 2024-09-05 at 3 12 37 PM" src="https://github.com/user-attachments/assets/a289b810-d3c8-49f8-a94b-78442313c272">

## 3. Show All Commands(⌘⇧p)에서 `Remote-SSH: Open SSH Configuration File...` 실행
<img width="603" alt="Screenshot 2024-09-05 at 3 18 34 PM" src="https://github.com/user-attachments/assets/267d6bad-f4af-41b5-aec3-634b4aa74559">

## 4. ~/.ssh/config 파일에서 작업

- 윈도우의 경우 `C:\Users\<사용자명>\.ssh\config` 입니다. 

<img width="609" alt="Screenshot 2024-09-05 at 3 23 50 PM" src="https://github.com/user-attachments/assets/959ce6a0-9891-4fd5-b85a-8af017a2bc76">

## 5. config 작성

`remote-ip`, `pemkey_path`에 적절한 값을 입력합니다. 

aws 접속 -> bastion public ip -> 나머지는 private ip
```
Host bastion
    HostName ${remote_ip}
    User ubuntu
    Port 22
    IdentityFile ${pemkey_path}  // 해당 인스턴스의 pem키는 토미가 제공해준 pem키를 사용합니다. 코드잽 pem키 아닙니다!!

Host zap-prod-a
    HostName ${remote_ip}
    User ubuntu
    IdentityFile ${pemkey_path}
    Port 22
    ProxyJump bastion

Host zap-prod-b
    HostName ${remote_ip}
    User ubuntu
    IdentityFile ${pemkey_path}
    Port 22
    ProxyJump bastion

Host zap-prod-db
    HostName ${remote_ip}
    User ubuntu
    Port 22
    IdentityFile ${pemkey_path}
    ProxyJump bastion

Host zap-dev
    HostName ${remote_ip}
    User ubuntu
    IdentityFile ${pemkey_path}
    Port 22
    ProxyJump bastion

Host zap-dev-db
    HostName ${remote_ip}
    User ubuntu
    IdentityFile ${pemkey_path}
    Port 22
    ProxyJump bastion

Host zap-monitor
    HostName ${remote_ip}
    User ubuntu
    Port 22
    IdentityFile ${pemkey_path}
```

## 6. Remote Explorer

측면의 Remote Explorer 버튼을 클릭해 SSH 연결이 가능한 Remote Host 목록을 볼 수 있습니다. 

<img width="368" alt="Screenshot 2024-09-05 at 3 37 04 PM" src="https://github.com/user-attachments/assets/4d8c4fa2-f5fe-4800-8c1f-cbfd2f49ec89">

두 버튼 중 하나를 눌러 접속합니다. 

<img width="314" alt="Screenshot 2024-09-05 at 3 52 46 PM" src="https://github.com/user-attachments/assets/46b8389e-8fa9-4e12-96de-0bcfc9a278f5">


## 7. Open Folder

원격 호스트에 접속했다면 다음과 같은 순서로 폴더를 열 수 있습니다. 

Explorer - Open Folder - OK - Trust 체크박스 선택하고 Yes

<img width="369" alt="Screenshot 2024-09-05 at 3 47 58 PM" src="https://github.com/user-attachments/assets/b2e724e7-248b-445e-8427-7c3bd7df781c">

<img width="603" alt="Screenshot 2024-09-05 at 3 50 45 PM" src="https://github.com/user-attachments/assets/1e866839-c7cb-437a-b9f4-75bf09b644ea">



## 참고자료

[Remote development over SSH | Visual Studio Code](https://code.visualstudio.com/docs/remote/ssh-tutorial)

[Remote Development using SSH | Visual Studio Code](https://code.visualstudio.com/docs/remote/ssh)
