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
```
~/srv/code-zap/dev/spring-log/output.log
~/srv/code-zap/dev/nginx-log/access.log
~/srv/code-zap/dev/nginx-log/error.log
```
### 사용 예
```shell
~ $ tail -f ~/srv/code-zap/dev/spring-log/output.log &
```