## 로그 출력

### 명령어
```
cat <로그 경로>
```
- 로그 파일 전체를 출력합니다. 
```
vim <로그 경로>
```
- vim으로 로그를 엽니다. 
- vim의 기능을 사용해 로그에서 특정 문자열을 찾는 등의 작업을 할 수 있습니다. 
```
tail -f <로그 경로>
```
- 파일의 마지막 10줄을 출력합니다. 
- 변경을 감지해 줄이 추가될 때마다 출력합니다. 
```
tail -f <로그 경로> &
```
- 백그라운드에서 tail 명령어를 실행합니다. 
	- 다른 작업을 하면서 터미널에 로그를 출력할 수 있습니다. 
	- 여러 개의 로그를 동시에 출력할 수 있습니다. 

### 자주 사용하는 경로
```shell
~/zap/spring/log/${date}/error.log
~/zap/nginx/access.log
~/zap/nginx/error.log
```
### 사용 예
```shell
$ tail -f ~/srv/code-zap/dev/spring-log/output.log &
```

## ANSI Color

- [ANSI Colors | Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=iliazeus.vscode-ansi) 확장 프로그램이 모든 인스턴스에 설치되어 있습니다. 

- 로그 파일을 VSCode에서 열면 다음과 같이 문자가 깨져 보입니다. 

<img width="639" alt="Screenshot 2024-09-10 at 1 43 59 PM" src="https://github.com/user-attachments/assets/e0b1e7d4-da56-49ac-85b9-d0964eafbdec">

- ⌘⇧p를 눌러 모든 명령어 찾기 창을 엽니다. 
- ANSI Text: Open Preview를 선택합니다.  
<img width="607" alt="Screenshot 2024-09-10 at 1 45 43 PM" src="https://github.com/user-attachments/assets/59be6d52-f430-4d7e-8c81-24bd9b78bbc2">

- 결과
<img width="573" alt="Screenshot 2024-09-10 at 1 48 57 PM" src="https://github.com/user-attachments/assets/1a42af67-de91-4bd4-af3e-8481329a1f19">

