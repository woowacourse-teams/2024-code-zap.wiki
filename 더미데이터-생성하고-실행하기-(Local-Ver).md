# 더미데이터 생성

## 초기 설정

#### 1. Python 설치 (pip 포함)
`brew install python`

#### 2. 필요한 패키지 설치 
> sqlalchemy -> SQL 쿼리를 Python 코드로 작성 가능
데이터베이스 테이블을 Python 클래스로 매핑
faker -> 더미데이터 생성 라이브러리
pymysql -> 

`pip install sqlalchemy faker pymysql`

#### 2-1. 가상 환경 생성 및 활성화 (2번 불가 시)
`python3 -m venv myenv`
`source myenv/bin/activate`

## Python과 Faker 라이브러리 사용하여 더미데이터 생성하기

#### 1. 스크립트 저장

[더미데이터 스크립트](https://github.com/woowacourse-teams/2024-code-zap/discussions/674#discussioncomment-10705561)

스크립트를 로컬에 파일로 저장

ex) vim dummy.py

#### 2. 로컬 db 도커 실행

더미데이터를 넣을 데이터베이스를 실행

#### 2-1. 스키마 파일 설정

로컬 Mysql 도커는 

# 더미데이터 넣기 