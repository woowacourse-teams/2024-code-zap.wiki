# 더미데이터 생성

## 초기 설정

#### 1. Python 설치 (pip 포함)
`brew install python`

#### 2. 필요한 패키지 설치 
> sqlalchemy -> SQL 쿼리를 Python 코드로 작성 가능(데이터베이스 테이블을 Python 클래스로 매핑해줌)
>
> faker -> 더미데이터 생성 라이브러리
>
> pymysql -> Python용 MySQL 클라이언트 라이브러리(MySQL 데이터베이스에 연결해서 SQL 쿼리를 실행해줌)

`pip install sqlalchemy faker pymysql`

#### 2-1. 가상 환경 생성 및 활성화 (2번 실패 시)

```
python3 -m venv myenv
source myenv/bin/activate
```

저는 2번 실행이 자꾸 안되어서 이 커맨드를 입력하고 다시 2번 실행하니 성공했습니다. 참고해서 진행해주세요~!

## Python과 Faker 라이브러리 사용하여 더미데이터 생성 & 넣기

#### 1. 스크립트 저장

[더미데이터 스크립트](https://github.com/woowacourse-teams/2024-code-zap/discussions/674#discussioncomment-10705561)

스크립트를 로컬에 파일로 저장

ex) vim dummy.py

#### 2. 로컬 db 도커 실행

더미데이터를 넣을 데이터베이스를 실행

#### 2-1. 스키마 파일 설정

로컬 Mysql 도커는 스프링에서 create-drop으로 되어있어 스키마가 아예 없을 겁니다.
스프링을 실행하거나 MySQL에 직접 스키마 DDL을 날려서 테이블을 생성해주세요.

#### 3. 스크립트 실행

`python3 dummy.py`

성공!

특정 테이블의 데이터 수를 늘리고 싶다면 스크립트에 어떤 부분을 수정해야 하는지 작성해놓았으니 참고해주세요~

<img width="1243" alt="스크린샷 2024-09-20 오후 11 13 13" src="https://github.com/user-attachments/assets/20543e68-c12f-4efc-a5ca-6cf78c3cc09e">