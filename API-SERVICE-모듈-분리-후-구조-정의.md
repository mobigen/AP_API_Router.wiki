![image](https://user-images.githubusercontent.com/15144878/231922707-519f2571-a24d-4153-b9d1-528bbf17cb22.png)

* API_SERVICE: project root directory
  * common_service: common_select, common_execute, login, etc. 공통적인 모듈
  * common_meta: els 관련 모듈
  * docker-compose.yml: common_service, common_meta 등의 각 모듈에서 생성한 도커 이미지를 실행

* 각 모듈 동일하게 패키지 구조 생성
  * common
    * config: DB, path, etc. 서버별 환경설정에 필요한 변수들
    * const: 환경에 관계없이 고정될 상수들
  * database
    * conn: sqlalchemy 연결 설정
    * mixin: model의 공통부분 정의 (id, created_at, updated_at, etc.)
    * models: ORM 객체 정의
  * routes
    * v1, v2, etc.: api 버전관리를 위한 분리
    * 각 버전 내에 자유롭게 API 모듈 생성
  * .env: 상용서버에서 적용될 DB 정보 등
  * Dockerfile: 각 모듈별 독립 이미지 생성
  * main.py: 각 모듈별 독립 실행을 위한 main
  * requirements.txt: 각 모듈별 필요 라이브러리
  ...

