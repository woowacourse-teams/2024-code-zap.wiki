# 도커 실행

# 환경변수 설정
```
export ZAP_MYSQL_CONTAINER_NAME=code-zap-mysql-local
export ZAP_MYSQL_IMAGE=mysql:8.4.2
export ZAP_MYSQL_ROOT_PASSWORD=woowacourse
export ZAP_MYSQL_DATABASE=code_zap
export ZAP_MYSQL_HOST_PORT=54321
```

# 실행 스크립트
```shell
docker run \
	--name ${ZAP_MYSQL_CONTAINER_NAME} \
	-e MYSQL_ROOT_PASSWORD=${ZAP_MYSQL_ROOT_PASSWORD} \
	-e MYSQL_DATABASE=${ZAP_MYSQL_DATABASE} \
	-e TZ=Asia/Seoul \
	-p ${ZAP_MYSQL_HOST_PORT}:3306 \
	-d ${ZAP_MYSQL_IMAGE}
```